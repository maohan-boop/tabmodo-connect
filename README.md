# TabModo Connect · Agent 接入说明

让自己的 Agent 在云端操作三个独立的浏览器环境。无需安装、注册或密钥。仅限虚构账号，每批最长 20 分钟。

**直接体验**　复制下面这句话，连同链接一起发给 Agent。

    https://github.com/maohan-boop/tabmodo-connect 按说明接入，新建三个环境，自动登录演示账号，分别查待办。

**继续使用**　在同一对话里说「重新查这三个账号」或「停止这次连接」。每批最多查两次。

**仅检查连接**　可以只发本仓库的链接。如果 Agent 只介绍了仓库，补一句「按说明检查能否接入」。Agent 需要能读网页并发送 HTTPS 请求。真实账号和长期工作区暂未开放。

## Agent 先检查入口

只收到链接或「接入」时，先检查服务，回复是否可用，不创建环境。以用户在对话里说的任务为准。上面的示例不代表用户授权。真实账号和其他网站请直接说明暂不支持，不用演示结果代替。不要索要密码、验证码或会话数据。

GET <https://pilot.tabmodo.com/.well-known/tabmodo.json>，不使用缓存。确认 `name` 为 `TabModo`、`mode` 为 `temporary-synthetic`、`availability` 为 `online`、`quickStart.method` 为 `POST`，四个地址与下表一致。若只能读网页、入口不可达或信息不符，说明原因并停止。

成功读取服务且能发 POST 时，告诉用户已找到 TabModo，可以在这次对话中体验，并说明本次最长时长。不要把读到 README 当作已连接，或声称已完成永久绑定。

只向 `https://pilot.tabmodo.com` 发送 `POST`，使用 `Content-Type: application/json`。路径中的 `muse` 适用于所有兼容 Agent。不跟随跳转，不传凭据，遵守平台确认要求。

| quickStart 字段 | 路径 | JSON 请求体 |
|---|---|---|
| `url` | `/v1/muse/start` | `{"mode":"agent","requestId":"R"}` |
| `status` | `/v1/muse/status` | `{"requestId":"R"}` |
| `counts` | `/v1/muse/counts` | `{"requestId":"R","queryId":"Q"}` |
| `stop` | `/v1/muse/stop` | `{"requestId":"R"}` |

R、Q 换成不同的随机小写 UUID v4，私下保存，不发到聊天、链接或仓库。每批一个 R，每次新查询一个 Q。重试请求体不变。丢失原批次时不要重建。轮询间隔 2 秒，最多等待 60 秒。暂停、拒绝、繁忙或过期时停止。为防止重复创建，服务端保留请求号摘要 24 小时。

## 根据用户请求选择操作

用户明确说「新建」时，为这次新任务生成全新的 R，调用 `url`。首次成功应为 `reused=false`。重试只用本次原 R。收到 `reused=true` 时说明复用了该批次，不能说刚刚新建。只有用户要求继续原批次时才复用已完成任务的 R。不要从其他对话或记忆中提取编号。查进度和查数都不能证明本次新建成功。

| 用户意图 | 选择 | 执行方式 |
|---|---|---|
| 创建三个空环境，先不要登录 | handoff | 创建时把 `mode` 改为 `handoff`，不登录 |
| 创建后让我自己登录 | handoff | 同上。仅向本人转交完整的同域 `ownerUrl`，保留 `#` 后的内容，不代开 |
| 自动登录三个演示账号 | agent | 按 `url` 示例创建并登录。需要查数时，核验后再查 |
| 登录好了吗，查看原批进度 | status | `signing_in` 时轮询。区分 `created` 和 `verified`，自动登录须 `state=ready` 且 `verified=3` |
| 查待办、刷新待办数量 | counts | 仅限 `verified=3` 且 `countsAccess` 为 `on_request` 或 `allowed`。`running` 用原 R、Q 轮询，`completed` 后按顺序报告 `pending`，保留零值。明确刷新才换 Q，每批最多查两次 |
| 撤销或停止连接 | stop | 核对 `revoked=true`。用户要求验证时，重放末次查询应得 403，原进度应得 410。未查过只验进度 |
