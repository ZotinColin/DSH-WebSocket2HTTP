# 验收说明

受测环境：DSH `0.2.1-rc.2`，Node `22.23.3`。核心传输验证于 2026-10-27 完成；`0.1.1` 补齐公开分发与中文显示元数据。

## 自动测试

```bash
npm test
```

16 项：6 项客户端测试、10 项真实 Node HTTP 集成测试。覆盖多流复用、单轮询、下行重放及确认、上行顺序、半关闭、业务错误、取消、断线新代次、BFCache 恢复、认证/来源拒绝、Cookie/Host 隔离、无关 Cookie 轮换、并发轮询、缓冲限制及 Peer disposal。

## 真实链路

测试路径为浏览器 → 公网 HTTPS／Cloudflare → OpenResty HTTPS 反代 → 本机 DSH → 插件 → 原生 Gateway。

使用 Chrome DevTools MCP 在页面执行前把 WebSocket 构造器替换为直接抛错的类，并统计调用次数。界面、目录选择、工作区创建、会话列表和实时订阅正常；6 条逻辑流共用一个页面 HTTP 会话。WebSocket 构造尝试数与网络请求数均为 0。

通过原生 `terminal/create` 创建临时 bash，再用 HTTP 承载的 `terminal/attach` 双向流写入：

```bash
printf 'DSH_HTTP_%s\n' 'DUPLEX_OK'
```

浏览器收到 `snapshot`、`ack`、`output`，实际输出匹配 `DSH_HTTP_DUPLEX_OK`；之后取消并关闭终端。保持页面打开时重启 DSH，页面无需重新登录即可恢复到 6 条流，WebSocket 尝试数仍为 0。

## 公网认证

| 条件 | 响应 |
| --- | --- |
| 未登录访问状态或 open | 401 |
| 伪造转发头但没有 Cookie | 401 |
| 有效 Cookie，非法 Origin | 403 |
| 有效 Cookie和合法公共 Origin | 200 |
| 只有 sessionId，没有 Cookie | 401 |
| 已认证关闭传输会话 | 200 |
| 重用已关闭会话 | 410 |

没有向仓库提交运行凭证、部署日志、用户会话或机器相关配置。模型回复、模型工具审批以及自行建立 WebSocket 的第三方插件不在本次验收范围内。

## 0.1.1 显示与安装

本机 profile 已由旧名称迁移为 `dsh-websocket2http`。原生插件详情实测显示“WebSocket 转 HTTP”、版本 `0.1.1`、新包 ID 与中文组件描述，状态为 `1 total · 1 running`。英文界面也按需求显示上述中文元数据。重载后 HTTP 连接保持正常，WebSocket 尝试数为 0。

## 0.1.2 大历史快照与持续 410 修复

真实使用中发现，原生 Web 界面用 `maxMessages: 500`、`turnWindow: { minMessages: 50, minTurns: 2 }`、`assistantStream: true` 读取历史时，一个历史快照超过原先的 2 MiB 队列限制。0.1.1 会销毁传输会话；重连再次读取同一快照，便进入 `open/send 成功 → poll 410` 循环。客户端自己的 2 MiB 下行缓冲检查也会拒绝这个快照。

对同一真实会话、同一历史读取参数只读复测：

| 版本 | 结果 |
| --- | --- |
| 0.1.1 | `poll` 返回 410，`transport session expired` |
| 0.1.2 | `poll` 返回 200，完整快照响应为 2,264,046 字节（约 2.16 MiB） |

修复改为基于客户端 ACK 的有界背压，常规队列目标为 2 MiB；空队列允许单个最大 32 MiB 的快照。大于单帧上限时仅失败对应逻辑流，返回明确的 `transport/frame-too-large`。客户端在消费者可接收时直接交付，在确实排队时等待容量；取消、离页、失效和 Peer disposal 都会解除等待。

30 项自动测试全部通过：12 项客户端、17 项真实 HTTP Host 集成、1 项真实 Host/Client 联调。联调并发接收一个 3 MiB 快照和 16 个 512 KiB 数据块，总计 11 MiB；消费者每块延迟 5 ms。内容完整有序，仅一个会话，HTTP 全部 200，失败数为 0，两端队列不超过单个大快照；退出后会话与任务均释放。

本机部署修复版并刷新原故障页面后，用户返回的诊断为：`sessions: 1`、`failures: 0`、`connected: true`、`streams: 7`、`bufferedBytes: 0`。没有把用户 Cookie、会话内容或业务会话 ID 写入此记录。

## 0.1.3 请求超时看门狗

生产反向代理链路（Cloudflare 边缘 + tunnel + 反代）上发现受限网络中间盒会黑洞请求：丢弃且不回 RST/FIN，浏览器 `fetch` 永不 settle。原生 Connection 没有 stall 看门狗，页面会冻结到手动刷新。

该修复最初于 2026-11-03 以就地补丁形式部署在独立服务器（SZ 机）的 v0.1.2 安装实例上，仅改 `client.js`，经一周真实使用验证无回退后原样合入本仓库：

| 项 | 内容 |
| --- | --- |
| 普通请求（open/send/close 非 beacon） | 30 秒超时 |
| poll 长轮询 | 35 秒（服务端挂起 20 秒 + 代理链延迟余量） |
| beacon 关闭请求（keepalive） | 不设超时，沿用原 signal |
| 实现 | `AbortSignal.timeout` 与业务 signal 经 `AbortSignal.any` 组合 |

超时触发时会话失败（carrier failure），由 DSH 原生连接层自动重建新会话；`snapshot()` 增加 `patch: 'fetch-timeout'` 运行时标记。自动测试新增"黑洞请求经看门狗失败会话"用例（注入 25 ms 短超时的 `AbortSignal` 模拟），31 项全部通过。

## 0.1.4 DSH 0.2.1-rc.5 兼容性核验与版本范围扩大

受测环境：DSH `0.2.1-rc.5`（`dsh web` 运行时），插件以 `link:` 安装于生产 `web` profile。此前该 profile 通过版本豁免（`dsh-websocket2http@0.1.3 → 0.2.1-rc.5`）运行本插件，本次核验旨在确认真实兼容后以 `engines.dsh` 范围替代豁免。

### 接口对照（rc.2 → rc.5）

逐一核对本插件依赖的全部内部接口在 `0.2.1-rc.5` 实现中的签名与形状：

| 依赖 | 用途 | rc.5 状态 |
| --- | --- | --- |
| `ctx.webServer.register({kind:'prefix', path, handler})` | 注册 `/api/http-transport` 前缀路由 | 存在，语义一致（重复路由仍抛错，最长前缀匹配） |
| `ctx.webServer.tapIndex(transform)` | 向 `index.html` 注入客户端脚本 | 存在，仍为行渲染后的原始转换层 |
| `ctx.connection.admit(request)` | 复用原生认证，返回 `{rejection}` 或 `{peer}` | 存在；`Peer` 仍含 `id` 与 `signal`，拒绝路径形状一致 |
| `ctx.typertGateway.wireStream.open(endpoint, payload, uplink, peer, signal)` | 分派原有逻辑流 | 存在，参数顺序与返回的异步可迭代一致 |
| `ctx.typertGateway.wireStream.failure(error)` | 业务错误转 RPC 失败 | 存在，仍为 `rpcError` 包装 |
| `__DSH_TRANSPORT__.openStream(endpoint, payload, signal, uplink)` | 浏览器侧载体 | rc.5 客户端 `installConnection` 仍以相同方式读取并调用；插件以展开合并保留 `fetch`／`streamBaseUrl` 等既有字段不受影响 |

### 运行时证据

- 31 项自动测试在 rc.5 环境全部通过（客户端 12、真实 HTTP Host 集成 17、真实 Host/Client 联调 1、黑洞超时 1）。
- `--dump-config` 组合中 `dsh-websocket2http` 行正常加载，未进入跳过列表；Host 日志无任何插件错误。
- 带 `Host: <trusted-host>` 探测 `GET /api/http-transport/status`，返回本插件 `admit()` 拒绝路径的 `401 application/json`（对照：未注册的 `/api/*` 路径走 dsh-auth 303 发牌流程），证明 `register` + `admit` + 处理器管线在 rc.5 上真实工作。
- 该生产实例即经本插件承载全部界面实时流量（本核验会话本身经此链路进行），服务重启后连接按预期恢复。

### 版本范围

`engines.dsh` 定为 `>=0.2.1-rc.2 <0.3.0-0`。两端端点已实测；上界同时排除 `0.3.0` 及其预发布。在 `0.2.1-rc.5` 运行时上移除版本豁免后按新范围正常加载。


## 0.1.5 DSH 0.3.0-rc.3

在独立 `DSH_HOME` 中使用官方 npm `@deepseek-ai/dsh@0.3.0-rc.3`（Node 24.24），使用 `dsh plugin --profile web add link:<插件目录>` 安装，无版本豁免。启动 `dsh web --host 127.0.0.1 --no-open`，在 Chromium 页面启动前禁用 WebSocket。未登录请求客户端脚本返回 401；登录后脚本及 open/send/poll 请求均返回 200，状态报告为 `0.1.5`，检测到活跃流，WebSocket 构造次数为 0。32 项 Node 自动测试通过，包含旧版 admission 的现有回归覆盖及新版已认证 Peer 的传递测试。

本次浏览器验收为本地隔离运行，未改动生产实例，也未重跑此前的公网反代测试。

同一 Chromium 冒烟也在官方 npm `@deepseek-ai/dsh@0.2.1-rc.5` 的独立实例中通过：未登录 401，登录后脚本及 open/send/poll 均为 200，存在活跃流，WebSocket 构造次数为 0。

## 0.1.6 不复用上游连接的 Nginx 反代

独立测试环境：官方 npm DSH `0.3.0-rc.3`、`dsh-web-startup-auth@0.1.18`、Node 24.24、Nginx 1.26.3。Nginx 以 `proxy_http_version 1.0` 和 `proxy_set_header Connection close` 连接 DSH，确保相邻请求使用不同的上游 TCP；保留原 Host，未启用上游 keepalive。未接触生产部署或模型凭证。

| 测试 | 结果 |
| --- | --- |
| 0.1.5 | `open` 200；上游连接关闭后 `activeSessions: 0`、`closedReasons.peer-disposed: 1`；随后 `send` 和 `poll` 均为 410 `missing-session` |
| 0.1.6 | 新 TCP 上 `send` 和 `poll` 均为 200，收到宿主的设备在线事件 |
| Chromium 禁用 WebSocket | 登入后活跃 8 条原生流，端到端测试中 WebSocket 构造数为 0 |
| 原生终端双向流 | `terminal/attach` 收到快照，从上行写入测试文本，收到 ACK 和含标记的真实 stdout |
| 页面连接恢复 | 从服务端关闭当前 HTTP 会话后，不刷新页面自动生成不同的会话 ID，重新建立 8 条流 |
| 独立登记者隔离 | 另一已登录浏览器不能使用前一浏览器的传输会话（410 `peer-mismatch`） |
| 宿主设备撤销 | 由另一个已识别设备请求退出，Token Provider 报告 `revoked`；被撤销的 Peer 直接关闭传输会话，下一次请求返回 401，另一设备保持在线 |
| 启动认证插件退出 | 正常退出清理两类 Cookie，下一次受保护的请求返回 401 |

DSH 的 WebServer 仍对每个请求运行认证。插件用 [Connection 的公开请求事实接口](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/packages/client/connection/src/rpc.ts#L97-L118) 为 `/open` 重新验证完全相同的请求事实，并使用会话的取消信号作为逻辑承载，不传入 TCP Socket；只有两次认证得到同一个 Peer 时才创建会话。已验证的原生 Token Provider [跟踪该信号](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.3/packages/host/authentication-token/src/login-peers.ts#L103-L129)，即使代理 TCP 关闭也保留原 Peer。显式关闭、正常的 65 秒空闲清理或插件卸载都会解除登记；凭证撤销仍由宿主杀掉 Peer，插件关闭轮询和逻辑流。后续请求必须重新通过认证，并匹配该 Peer、Cookie 与 Host；不会用 sessionId 代替鉴权。

32 项 Node 测试通过，包含真实 Node HTTP 反代的不复用 TCP、原 Peer 保留、逻辑承载释放、认证拒绝和既有传输回归。同配置下另用官方 DSH `0.2.2-rc.5` 验证旧路径：登录后脚本和 open/send/poll 均为 200，活跃 5 条流，失败数和 WebSocket 构造数为 0。

## 0.1.7 DSH 0.3.0-rc.4 回归

以官方 npm 的 `0.3.0-rc.4`（`latest` 与 `next`）及 `0.3.0-rc.3`、启动认证插件 `0.1.18`、Nginx `1.26.3` 和 Chromium 复测。Nginx 到 DSH 使用 HTTP/1.0 与 `Connection: close`，不复用上游 TCP。两版均以普通 DSH CLI 流程安装插件，不使用兼容豁免。

- 独立上游连接上的 `open/send/poll` 均为 HTTP 200，收到原生在线事件。Chromium 禁用 WebSocket 后维持 8 条原生流，WebSocket 构造数为 0。
- 原生终端收到快照、输入确认和实际输出；关闭 HTTP 会话后，不刷新页面即换用新会话 ID 并恢复订阅。
- 独立登录仍不能使用对方的会话；原生设备撤销关闭原 Peer，后续请求返回 401，另一设备继续在线。启动认证插件退出后受保护请求同样返回 401。
- 同配置用 `0.2.2-rc.5` 回归：浏览器活跃 4 条原生流，收到事件，传输请求均为 200，WebSocket 构造数为 0。另有 32 项 Node 自动测试通过。

本次仅扩展版本声明及更新版本元数据，不改变传输或鉴权逻辑。

## 0.1.8 DSH 0.3.0-rc.5 与 0.4.0-alpha.1

2026-12-26，以官方 npm 固定版本 `0.3.0-rc.5`（next）与 `0.4.0-alpha.1`（alpha）、Node 24.24、Nginx 1.26.3 和 Chromium 在独立测试 profile 中验证。Nginx 到 DSH 使用 HTTP/1.0 和 `Connection: close`，关闭上游连接复用。原版 0.1.7 在两版上均被常规 CLI 兼容检查拒绝安装；候选 0.1.8 加入精确声明后正常安装并加载，无兼容豁免。

| 测试项 | rc.5 + 启动认证插件 0.1.18 | Alpha.1 + DSH 原生启动令牌认证 |
| --- | --- | --- |
| 匿名 open | 401 | 401 |
| 独立 TCP 的 open/send/poll | 三项均 200，原生在线事件 | 三项均 200，原生在线事件 |
| Chromium 禁用 WebSocket | 8 条原生流，尝试数 0 | 9 条原生流，尝试数 0 |
| 原生终端 | 快照、输入 ACK、真实 stdout | 快照、输入 ACK、真实 stdout |
| 服务端关闭传输会话 | 新会话 ID，恢复 8 条流 | 新会话 ID，恢复 9 条流 |
| 独立浏览器及宿主设备撤销 | 隔离，撤销原 Peer；原浏览器后续请求 401，另一浏览器在线 | 隔离，撤销原 Peer；原浏览器后续请求 401，另一浏览器在线 |
| 启动认证插件退出 | 清理 Cookie，后续请求 401 | 不适用，未安装第三方登录插件 |

`dsh-web-startup-auth@0.1.18` 对 DSH 的依赖声明不包含 0.4 Alpha，宿主常规 CLI 拒绝安装，最新公开 0.2.2 的依赖声明也不包含该版本。因此 Alpha 的测试只使用 DSH 自带的启动令牌和签名 Cookie；不能据此认为第三方登录插件组合兼容。

32 项 Node 自动测试全部通过。此版本仅更新精确兼容声明、版本元数据及文档，未改变传输或鉴权逻辑。未连接真实生产部署、模型服务或真实用户凭据；历史 0.2.x 和 rc.3/rc.4 的结论为前版已测结果。


## 0.1.9 DSH 0.4.0-rc.1 与 0.4.0-alpha.3

2026-12-29，在独立测试 profile 内使用官方 npm 固定版本 `0.4.0-rc.1`（latest/next）与 `0.4.0-alpha.3`（alpha）、Node 24.24、Nginx 1.26.3 和 Chromium 复测。两版的 CLI 版本和 npm lock integrity 均已核对；原版 0.1.8 对两版均被常规 CLI 拒绝安装，候选 0.1.9 以精确版本声明正常安装及加载，无兼容豁免。Nginx 至 DSH 使用 HTTP/1.0 和 `Connection: close`，关闭上游连接复用。

两版使用 DSH 自带的启动令牌与签名 Cookie 认证，结果一致：

| 测试项 | 结果 |
| --- | --- |
| 匿名 open；仅凭 sessionId；有效 Cookie 但非法 Origin | 401；401；403 |
| 独立 TCP 的 open/send/poll | 三项均 200，原生在线事件 |
| Chromium 禁用 WebSocket | 9 条原生流，尝试数和初始失败数均为 0 |
| 原生终端 | 快照、输入 ACK、实际 stdout |
| 显式关闭与页面重连 | 已关闭会话返回 410；页面自动建立新会话 ID，恢复 9 条流 |
| 独立浏览器及宿主设备撤销 | 另一浏览器不能复用传输会话；宿主撤销旧 Peer，后续请求 401，另一浏览器在线 |

Cordis 在两版中仍归一化旧的点式关联服务名称为冒号式名称，现有认证依赖无需改写。上述验收实际使用宿主 `host-authentication-token`，验证了凭证撤销，不涉及第三方登录插件。目前官方 npm 的 `dsh-web-startup-auth@0.2.2` 声明的 DSH 兼容范围上限仍为 `<0.4.0-0`，不包括这两版；未绕过其声明或声称该组合兼容。

32 项 Node 自动测试通过。仅更新兼容声明、版本元数据及文档；未连接真实生产部署、模型服务或用户凭证，未重跑未修改的旧版本历史验收。
