# dsh-phone-remote

[dsh-web-remote](https://github.com/) 的 DSH Host 插件：把一台运行 [DeepSeek
Harness](https://github.com/) 的电脑接入中继（relay），让手机通过专用移动壳远程
使用它——会话列表、流式对话、审批、附件、终端、文件浏览，全部经中继转发。

**在线演示**：[yubi233.github.io/dsh-phone-remote](https://yubi233.github.io/dsh-phone-remote/)
—— 纯前端 mock（静态页，无 relay、无真实会话），渠道名已脱敏为「演示渠道 A–E」，
数据全部在浏览器内模拟。

一个包，两个半区：

- **Host 半区**（`lib/index.js`，Node）：cordis 插件。向 relay 注册本机、维持出站
  WebSocket、把手机 RPC 桥接到 DSH；并在 DSH web GUI 的 `/api/web-remote/*` 挂本地
  控制台路由（仅本机/同源可访问）。
- **Client 半区**（`lib/client.js`，浏览器）：在 DSH web GUI 注入两个入口——
  **设置 → 手机远程**（完整页，打开即出配对二维码）和 **插件 →
  dsh-phone-remote** 详情页底部的同款区块。两处都能配置中继、生成配对码、管理
  已配对设备——不需要改任何配置文件或敲命令。

## 安装

```sh
dsh plugin --profile web add dsh-phone-remote
```

重启 profile（`dsh web`），设置导航出现「手机远程」即安装成功。

## 用法：装完即用（局域网模式，默认）

**不需要单独部署任何东西。** 插件内置 relay 与手机壳静态页：安装后自动在本机
启动中继（默认端口 8787，被占用时自动换端口），监听局域网。

1. 打开 DSH 网页 → 设置 → **手机远程**。状态卡直接显示**局域网地址**，例如
   `http://192.168.1.23:8787`，并自动生成配对二维码。
2. 手机连同一个 Wi-Fi，打开该地址即可使用；或点「配对手机」扫码；把地址发给
   别人也行。
3. 已配对设备可在面板里随时撤销。

Host 进程重启后自动恢复本地中继；设备配对记录持久化在
`~/.dsh/storages/web_remote_local_relay.json`。

## 可选：接入外部 relay（服务器模式）

要让手机在局域网外也能访问（例如公网 VPS），在面板「中继服务器」里填外部
relay 地址与注册令牌 →「保存并连接」；随时可点「使用局域网模式」切回。
外部 relay 的最小环境变量：

| 变量 | 作用 |
|---|---|
| `HOST` / `PORT` | 监听地址（公网部署必须前置 TLS） |
| `RELAY_REGISTRATION_TOKEN` | 注册本插件的共享密钥（公网必设） |
| `RELAY_TRUST_PROXY=1` | 反向代理后按真实客户端 IP 限速 |
| `RELAY_STORE_FILE` | 配对与令牌持久化 |
| `RELAY_STATIC_DIR` | 可选：托管手机壳静态页（本包 `shell/` 目录） |

## 从部署配置固定（可选）

不想用面板配置时，在 patch 行里带 config（此时面板修改会覆盖这里的值）：

```yaml
- insert:
    - id: web-remote-host
      name: 'dsh-phone-remote'
      config:
        relayHttpUrl: https://relay.example.com
        hostId: <uuid>
        hostSecret: <secret>
        hostName: my-mac
        registrationToken: <RELAY_REGISTRATION_TOKEN>
```

## 手机推送（Android，无需 GMS）

Host 可以把一条通知推给已配对设备的推送监听器（配套 Android App：
<https://github.com/wujingquan/dsh-phone-push>）。

**发（本机 console 路由，同源 / 回环鉴权）**

```http
POST /api/web-remote/push
Content-Type: application/json

{ "kind": "user-questions", "title": "DSH 需要人工介入",
  "body": "publish 前确认？", "sessionId": "session-…" }
```

响应 `{ "ok": true, "delivered": 1 }`：`delivered` 是当前在线的推送监听数
（0 表示没有手机连着）。`kind` / `title` / `body` 必填，分别 ≤ 80 / 200 / 1000 字符。

**收（relay WebSocket）**

连接 `GET /v1/push?token=<deviceToken>`（与手机壳同一个 device token）。不需要 hello；
连接建立后只收消息，可发 `{type:"ping",ts}` 保活。

```json
{ "type": "push", "id": "…", "kind": "user-questions",
  "title": "DSH 需要人工介入", "body": "…", "sessionId": "…", "ts": 1760000000000 }
```

- **不占「单手机」的 device 连接名额**：PWA 手机壳与推送监听可以同时在、互不踢线。
- 多台监听器都会收到；Host 发一条 push 后 relay 回 `{type:"push_ack",id,delivered}`。
- 撤销设备会同时断开 phone shell 与推送监听；设备离线时 push 直接丢弃（无离线队列）。
- 推送走同一个 Host 的 `/v1/ws` 连接（新的 `push` 控制消息），不需要额外 HTTP 入口。


**会话深链**：客户端插件（`src/client/index.tsx`）监听页面 hash
`#dsh-session=<sessionId>&n=<nonce>`（及插件 apply 时读一次）。等
`sessions.list.phase === 'ready'` 后调 `ctx.uiWorkspace.openSession(sessionId)`，
并 `history.replaceState` 清掉 hash（要在 openSession 前清：openSession 改 list 会触发
自己的 subscribe 回调 → 无限递归）。

- 冷启动时官方 boot 的 `restoreSelection` 可能晚一步把选择写回上次会话：
  700ms 后核对 `localStorage['dsh.sessions.current']`，不一致就再调（最多 2 次）。
- Android 的 `ShellActivity` 在通知点击 / 新建加载时设置这个 hash（见 dsh-phone-push）。

## 官方 DSH Web 的一键登录：`GET /v1/device/web-login`

App 内打开的是 **官方 DSH Web**（`:8090` 的 `dsh-web-frontend`），不是手机壳。它需要
`?token=<launchToken>` 换 cookie，而 launchToken 每个进程随机 —— 所以 host 现场生成：

```http
GET /v1/device/web-login
Authorization: Bearer <deviceToken>
→ 200 { "webUrl": "http://10.66.66.2:8090", "loginUrl": "http://10.66.66.2:8090/?token=..." }
```

- 仅 **内置 local relay** 模式提供（relay 的 `webLogin` 回调 → `resolveWebLogin()`；
  它 `emit('webserver/entry-url')`，由 auth 插件补上已认证的 URL）。
- 外部 relay 模式没有这个端点（404），App 会自动回退到手机壳。
- 无效/缺失 deviceToken → 401。
- 测试：`device web-login lookup`（relay.test.ts）。

## 安全模型

- 配对是一次性 256-bit token（默认 5 分钟过期），claim 端点免鉴权但按 IP 限速；
  换取的 device token 只返回一次，relay 只存哈希。
- 控制台路由只接受本机回环或同源浏览器请求，跨源一律 403。
- 单 Host 单手机：第二台设备接管在 60 秒内升级为冲突，可在面板撤销后重新配对。
- 日志不出现 token、prompt、附件内容。

## 已知限制

- 手机壳与 relay 的部署（含 HTTPS、登录门）不在本包内，见仓库 `deploy/README.md`。
- 审批/提问按 Session 路由；Host 进程重启后等待中的旧审批不可回答。
