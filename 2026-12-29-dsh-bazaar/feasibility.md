# 两个 BCN 插件能否装完就用

[图文计划](plan.md) · [全部截图](README.md) · [市场](market.md) · [验收对照](coverage.md)

2026-12-29 · 可行性分析，尚未开发两个插件。

**可以在 BCN 启动时自动准备面板。** 用户在 BCN 安装并启用聊天或管理插件，想用时直接运行 `dsh web`。不用手工解包、安装 dsh 扩展或加启动参数。安装、节点启动和重连都不拉起 Web 或打开浏览器。

## 启动时做什么

1. BCN [启动已配置的实例](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/service/supervisor.lua#L1212-L1227)。聊天在 [connect](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/lualib/agent/channels.lua#L263-L296)、管理在 [start](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/service/supervisor.lua#L367-L388) 时准备文件，先于 WebSocket 连接。运行中启用走相同入口。只装包、没配置实例时，插件代码尚未运行。
2. 两包各自内嵌同一份扩展，沿用 harness 把资源打进 Lua 模块的方式。在同机用户的 `$DSH_HOME/profiles/web/` 下写好 `bazaar/` 里的扩展文件，再把下面这一项合入 `cordis.patch.yml`。默认目录为 `~/.dsh/profiles/web/`。同一入口只写一次，已有内容相同时跳过。保留用户其他设置，不能把下面的示例整段覆盖到已有文件。
3. 用户运行 `dsh web`，dsh 自动加载该入口。两类插件各自连接 Host，互不等待。Web 关闭时各自退避重连，其他渠道照常工作。远端节点直接连接已有 Host，无需在远端写本机面板。

```yaml
- insert:
    - id: bazaar-preview
      name: "./bazaar/index.js"
```

**BCN 只需为这一步补 channel 文件授权。** 当前[清单](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/manifest.go#L108-L126) 拒绝 channel 申请 `fs_read`、`fs_write`。改为按目录批准后即可复用 [bcn.fs](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/lualib/bcn/fs.lua) 读写获批目录。节点级桥已经能申请。授权时说明该目录可影响 dsh 加载的代码。[现有路径判断](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/grant.go#L117-L139) 还默认包括智能体工作区，channel 的文件权限应只按获批路径判断。无需给插件进程执行权或在安装器中加入 dsh 专用逻辑。

## 直接运行 dsh web 的实测

[官方实现](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/boot/app-boot/src/profile.ts#L208-L233) 初始化时保留已有的用户 patch，随后[读取该文件](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/boot/app-boot/src/profile.ts#L799-L803)。

在 Linux、Node 24.24.0、官方 dsh 0.4.0-rc.1 上，使用全新的隔离目录，预先放入预览扩展 0.1.2 和上面的 patch。首次运行前没有 Web 的 `package.json`。从另一个工作目录执行 `dsh web --port 4677 --no-open`，仅指定测试端口和关闭自动开浏览器。没有调用 `dsh plugin add` 或传入 `--patch`。

| 操作 | Host 入口执行次数 | Chromium 的 Bazaar 按钮 | 点击后面板数 |
| --- | --- | --- | --- |
| 首次启动 | 1 | 1 | 1 |
| 停止后以相同配置重启 | 1 | 1 | 1 |

dsh 保存欢迎页设置后，原有 Bazaar 入口和新设置都在，重启仍生效。这里只验证了 dsh 读取预置文件和加载面板，数据为示例。BCN 插件自动写入、并发启用和真实连接尚未验证。

## 现有 dsh harness 如何加载 patch

现有 [harness 的 bridge.lua](https://github.com/open-bazaar/plugin-harness-dsh/blob/5dbfbd77bdeede4aaeac098c4ee433b5cc4e4f0c/bridge.lua#L956-L1011) 在智能体工作区临时写入 `.bcn-dsh-<随机串>/bridge.mjs` 和 `patch.json`。patch 禁用 `sdk-jsonrpc-server` 和 `tool-ask-user`，将后台任务完成通知设为 `quiet`，用 `file://` 插入自己的 RPC 服务。[transport.lua](https://github.com/open-bazaar/plugin-harness-dsh/blob/5dbfbd77bdeede4aaeac098c4ee433b5cc4e4f0c/transport.lua#L96-L124) 启动 `dsh --profile sdk --patch <绝对路径>`，经标准输入输出收发逐行 JSON，关闭时[清理文件](https://github.com/open-bazaar/plugin-harness-dsh/blob/5dbfbd77bdeede4aaeac098c4ee433b5cc4e4f0c/bridge.lua#L911-L954)。这次加载只影响它启动的 SDK 进程。Web 版同样由插件准备文件，改用 dsh 自己会读取的 Web 配置，保留用户自行启动的方式。

## 其余接口

| 要求 | 核对结果 | 建议 |
| --- | --- | --- |
| 两插件分别安装、分别运行 | [安装收据](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/store.go#L193-L240) 按名称区分包，已安装的包不能原地变更类型 | 两个清单使用不同名称，例如 `channel-dsh`、`bridge-dsh`。保留已有运行时的 `dsh` 名称。聊天按智能体绑定，管理按电脑绑定 |
| 双向实时通信 | [BCN WebSocket 客户端](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/lualib/bcn/websocket.lua) 已有连接、心跳、收发和关闭。[dsh Web Host](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/host/webserver/README.zh.md) 提供 `registerUpgrade` | 两种用途各用一个具名路径，由各自的 BCN 实例主动连接。多智能体时允许多条聊天连接。只对实际目标申请网络权限，回环或内网需声明 `private_hosts` |
| 管理和跨渠道只读 | [节点级实例](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/service/supervisor.lua#L367-L433) 能按包名启动，[已有方法](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/service/supervisor.lua#L739-L1033) 包括智能体配置、联系人审批、活动和会话查询 | 复用节点级实例和逐方法授权。现有代码里该类型叫 `starlink`，类型名与具体插件、通信协议分开。无须安装或接入 Starlink、Legacy、BCS。若要求连类型名也独立，需调整宿主，不能直接声明当前不接受的 `kind = "bridge"` |
| 新版市场 | [当前远程插件接口](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/main.go#L109-L148) 只有 `providers` 与 `apply`。后者重载本机已装包。[清单](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/manifest.go#L68-L87) 仍拒绝未知键 | 市场单独补节点查询、预览、安装、更新、批准、卸载和结果查询，复用 CLI 的校验和收据。按[图片计划](market.md)处理可选图片。这些不阻塞先验证聊天 |

## 真实联调待验证

- **连接和身份。** 验证受保护的 WebSocket 升级、配对、失效及撤权。非回环连接用 WSS。将设备与用途、[宿主登录身份](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/host/authentication-token/README.zh.md)与 Bazaar 资源权限分别核验。管理桥仅开放明确操作，禁用通用消息请求与任意服务转发。验证不同用户不能读到彼此未分享的资源。
- **只装聊天。** 验证 [channel 的身份与重试](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/lualib/agent/channels.lua#L211-L307) 和真实收发。没有 bridge 时，聊天记录与补取使用本渠道已确认的数据，不能借用管理权限。未确认送达的消息不得显示成功。
- **只装管理。** 验证 Host 不在线时节点级实例的启动仍能返回。恢复后可按授权查看会话、搜索和审批。包括 dsh 在内的所有历史均无发送入口，其他渠道也不能通过提醒或重试间接发言。
- **两种安装顺序。** 先装任一方，分别在 Web 关闭和运行时加装另一方。核对已有配置、并发启动、升级和重启后只保留一个入口，写入失败可重试。卸载任一方不影响另一方。普通停机不删除共享文件，最后卸载时的清理需单独验证。
