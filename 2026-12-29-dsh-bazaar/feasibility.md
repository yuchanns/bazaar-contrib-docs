# 两个 BCN 插件能否装完就用

[图文计划](plan.md) · [全部截图](README.md) · [市场](market.md) · [验收对照](coverage.md)

2026-12-29 · 可行性分析。下面区分现有能力、隔离实测和待实现的设计。未开始产品开发。

**用户可以只选一个 BCN 插件，也可以两个都装。** 各自带齐 dsh 侧所需文件，各自通过 WebSocket 与 dsh Web Host 通信。用户决定何时运行 `dsh web`。安装、升级、节点启动、掉线和重连都不启动 Web 服务或打开浏览器。

**现有接口足够做聊天和部分节点管理。** 用户手动执行 `dsh web --patch <路径>` 就能加载本地面板，无需登记。若希望装任一 BCN 包后直接运行 `dsh web` 就出现 Bazaar，仍需让 Web 配置能找到随包扩展。新版市场的远程装卸和 `icon` 另有缺口。无需为了 WebSocket 修改 BCN SDK，也无需给节点引入 dsh 模型或第三个 BCN 插件。

## 当前边界

| 要求 | 核对结果 | 建议 |
| --- | --- | --- |
| 两插件分别安装、分别运行 | [安装收据](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/store.go#L193-L240) 按名称区分包，已安装的包不能原地变更类型 | 两个清单使用不同名称，例如 `channel-dsh`、`bridge-dsh`。保留已有运行时的 `dsh` 名称。聊天按智能体绑定，管理按电脑绑定 |
| 双向实时通信 | [BCN WebSocket 客户端](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/lualib/bcn/websocket.lua) 已有连接、心跳、收发和关闭。[dsh Web Host](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/host/webserver/README.zh.md) 提供 `registerUpgrade` | 两种用途各用一个具名路径，由各自的 BCN 实例主动连接。多智能体时允许多条聊天连接。只对实际目标申请网络权限，回环或内网需声明 `private_hosts` |
| 管理和跨渠道只读 | [节点级实例](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/service/supervisor.lua#L367-L433) 能按包名启动，[已有方法](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/service/supervisor.lua#L739-L1033) 包括智能体配置、联系人审批、活动和会话查询 | 复用节点级实例和逐方法授权。现有代码里该类型叫 `starlink`，类型名与具体插件、通信协议分开。无须安装或接入 Starlink、Legacy、BCS。若要求连类型名也独立，需调整宿主，不能直接声明当前不接受的 `kind = "bridge"` |
| 从 BCN 一次安装 | [归档](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/archive.go) 可以包含面板和 patch。[安装命令](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/plugin.go#L148-L215) 保存包、通知节点应用、按需保存选项，没有向 dsh 登记。[权限规则](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/manifest.go#L101-L124) 只允许 harness 申请执行进程 | 由本机安装器按批准范围登记随包扩展。保持 Lua 插件现有权限，不开放任意安装脚本。若保持 BCN 不变，可在用户启动时从已批准的包提取扩展并带上 `--patch`，需要额外的启动步骤 |
| 新版市场 | [当前远程插件接口](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/main.go#L109-L148) 只有 `providers` 与 `apply`。后者重载本机已装包。[清单](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/manifest.go#L68-L87) 仍拒绝未知键 | 市场单独补节点查询、预览、安装、更新、批准、卸载和结果查询，复用 CLI 的校验和收据。按[图片计划](market.md)处理可选图片。这些不阻塞先验证聊天 |

## 现有 dsh harness 如何加载 patch

现有 [harness 的 bridge.lua](https://github.com/open-bazaar/plugin-harness-dsh/blob/5dbfbd77bdeede4aaeac098c4ee433b5cc4e4f0c/bridge.lua#L956-L1011) 在智能体工作区临时写入 `.bcn-dsh-<随机串>/bridge.mjs` 和 `patch.json`。patch 禁用 `sdk-jsonrpc-server` 和 `tool-ask-user`，将后台任务完成通知设为 `quiet`，用 `file://` 插入自己的 RPC 服务。[transport.lua](https://github.com/open-bazaar/plugin-harness-dsh/blob/5dbfbd77bdeede4aaeac098c4ee433b5cc4e4f0c/transport.lua#L96-L124) 启动 `dsh --profile sdk --patch <绝对路径>`，经标准输入输出收发逐行 JSON，关闭时[清理文件](https://github.com/open-bazaar/plugin-harness-dsh/blob/5dbfbd77bdeede4aaeac098c4ee433b5cc4e4f0c/bridge.lua#L911-L954)。这次加载只影响它启动的 SDK 进程。Web 面板可复用加载方式，保留自己的 Web 服务、原有工具和 WebSocket 通信。

**隔离对照。** Linux、Node 24.24.0、dsh 0.4.0-rc.1，使用另一份全新配置，未执行 `dsh plugin add`。手动解包预览扩展 0.1.0，给 Host 入口加加载标记。临时 patch 只包含以下一项，用实际文件 URI 代替示意路径。[Web 客户端加载器](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/client/modules/src/index.ts#L819-L923) 可从入口向上找到包清单，再按 `dsh.client` 和 `./client` 导出加载浏览器资源。

```json
[{"insert":[{"id":"bazaar-preview","name":"file:///absolute/path/bazaar/index.js"}]}]
```

| 同一 Web 配置，两次启动 | Host 入口执行次数 | Chromium 中的 Bazaar 入口 | Web 配置的 package.json |
| --- | --- | --- | --- |
| `dsh web --patch /absolute/path/patch.json` | 1 | 1 个，点击后面板挂载 | 与启动前逐字节一致 |
| 停止后改用 `dsh web` | 0 | 0 个 | 与启动前逐字节一致 |

**还需决定用户如何启动。** [BCN 目前保存 ZIP 和收据](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/store.go#L278-L297)。[权限规则](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/manifest.go#L101-L126) 和 [文件模块授权](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/cmd/bcn/internal/plugins/grant.go#L29-L46) 限制了谁能写文件。聊天插件单装时用不了 `bcn.fs`，节点级桥可申请指定目录写权限，但聊天不能依赖它。两者都不能启动 dsh。

- **用户带 patch 启动。** 可以不改 BCN 的安装逻辑。需要用户或启动脚本从已批准的包准备磁盘上的扩展和 patch，双装时只加载一份，退出后可清理。上面验证了已解包时的加载效果，未实现自动提取。
- **用户直接运行 `dsh web`。** 需要提前让 Web 配置引用磁盘上的扩展。下面按 BCN 安装器代办登记的候选方案展开，未定案。两种方案均由用户决定何时启动 Web。

## 从安装到使用（直接运行 dsh web 的方案）

1. **选择。** 在有 dsh CLI 的电脑上，用本人的 Web 配置安装任一 BCN 包。安装时选定目标智能体或电脑，确认授权与连接信息。支持先装包后绑定，未绑定显示待配置。不能默认给所有智能体加渠道。
2. **登记。** 两包均附带同一份完整 Bazaar 扩展，包括 `package.json`、`cordis.patch.yml`、Host 与客户端资源。由 BCN 安装器展示将修改的本机 Web 配置并随安装确认。对同一配置只登记一个扩展。dsh 继续按[已启用的包](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/boot/app-boot/src/profile.ts)加载 patch，不改 dsh 源码或覆盖用户的 patch。
3. **启动。** dsh 未运行时安装可以结束，BCN 也能正常启动。用户运行 `dsh web` 后，Host 挂载一个 Bazaar 面板，接受已配对实例的连接。首次配对确认设备与用途。之后同一绑定无需反复安装。关闭标签页与停止 Host 分开处理。
4. **停用。** 用户停止 dsh Web 后，两路分别离线。各自后台退避重连，停止或解绑时取消。禁止阻塞节点启动、刷屏或反复拉起 dsh。其他渠道继续工作。重新启动后按各自确认位置恢复。
5. **升级和移除。** 用稳定的扩展目录，避免链接指向将被清理的暂存文件。相同扩展摘要复用。更新待批准时不替换现用扩展，混装时不因后装旧包降级。移除任一方不能断开另一方。仅在最后一个使用方移除且登记确由 BCN 创建时注销。用户已有安装、个人设置和历史保留。

**同机是自动登记的前提。** 目标由 dsh 所在机器、系统用户和 Web 配置共同确定。远端节点可以连接已有 Host，不能靠远端 BCN 的本地安装去修改另一台电脑的 dsh。没有 CLI、选错配置或登记失败时要显示具体状态，允许从 BCN 重试，不能宣称面板已就绪，也不自动安装 dsh 本体。

## 已实测及待验证

在 Linux、Node 24.24.0、官方 dsh 0.4.0-rc.1 的全新独立 `DSH_HOME` 与 `DSH_AGENTS_HOME` 下，用预览扩展 0.1.2 运行[官方插件命令](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/apps/cli/src/plugin.ts)。以下是登记机制的验证步骤，正式用户只从 BCN 操作。

| 操作 | 实际结果 |
| --- | --- |
| 没有预先启动 Web，执行 `dsh plugin --profile web add "link:$PWD/bazaar"` | 创建 Web 配置，扩展进入依赖与启用列表，命令退出。未启动 Web 服务 |
| 重复同一命令 | 两次的 Web 配置 `package.json` 逐字节相同 |
| 执行 `dsh plugin --profile web remove dsh-bazaar-preview` | 依赖与启用列表都不再包含预览扩展 |

本表只验证独立登记。此前[面板截图](README.md)来自另一次独立加载，使用演示数据。以下各项仍需真实 BCN、真实插件和 dsh 联调，不能凭预览判定通过。

- **连接和身份。** 验证受保护的 WebSocket 升级、配对、失效及撤权。非回环连接用 WSS。将设备与用途、[宿主登录身份](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/host/authentication-token/README.zh.md)与 Bazaar 资源权限分别核验。管理桥仅开放明确操作，禁用通用消息请求与任意服务转发。验证不同用户不能读到彼此未分享的资源。
- **只装聊天。** 验证 [channel 的身份与重试](https://github.com/yuchanns/bazaar-compute-node/blob/7b34e66038d41e3d01e91127675104e492f39cdb/lua/lualib/agent/channels.lua#L211-L307) 和真实收发。没有 bridge 时，聊天记录与补取使用本渠道已确认的数据，不能借用管理权限。未确认送达的消息不得显示成功。
- **只装管理。** 验证 Host 不在线时节点级实例的启动仍能返回。恢复后可按授权查看会话、搜索和审批。包括 dsh 在内的所有历史均无发送入口，其他渠道也不能通过提醒或重试间接发言。
- **两种安装顺序。** 先装任一方，分别在 Web 关闭和运行时加装另一方，核对只有一个面板、没有重复路由。轮流停用、升级、卸载、重装，模拟登记中断和两个版本混装，核对现用扩展、权限、连接和收据。
