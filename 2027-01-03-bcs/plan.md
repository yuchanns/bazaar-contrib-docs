# 用 SpaceNet 重建 Bazaar Compute Server

**路线草案 · 2027-01-03 · Lua 优先 · BCS 产品代码仅限 `cmd/bcs/`**

[代码分工](#代码写在哪里) · [Skynet 实例](#从-skynet-web-项目借哪些做法) · [连接与数据流](#谁接请求谁持有连接) · [实施顺序](#四个里程碑) · [操作验收表](acceptance.md)

第一步用一次实际操作验证架构。管理员打开电脑页，登记一台真实 BCN，页面无需刷新就从离线变为在线，随后出现该节点的版本和资源读数。停止节点、重新连接，两个标签页都跟着更新。网页、事件流和节点连接共用一个端口。只停掉 SpaceNet 监听，三者都不能再建立新连接。

**按四个里程碑、八项可独立验收的工作推进。** 先证明请求确实由 SpaceNet 接管，再做管理、聊天与插件。第一项包含节点命令和 Starlink 插件的两项配套改动，一起验收。各项按依赖顺序提审，复杂功能可继续拆分。每个 PR 从上一项合入后的主线开始。旧的 [#283](https://github.com/yuchanns/bazaar-compute-node/pull/283) 已关闭，分支已删除，未合入。本文只规划工作，下面的验收项都还需要在新 BCS 上实测。

## 已定范围

- 独立命令 `cmd/bcs`，独立数据目录 `~/.bcs`、配置、数据库、插件和升级路径。支持 `go install`。不通过 `bcn` 安装或升级 BCS。若需搬迁历史数据，另定 `cmd/migrate-bcs` 的范围，不改写旧库。
- 保留 0.3 的页面风格和用户操作。以[桌面与窄屏设计](../2026-10-08-plugins/design/README.md)、[原功能清单](../2026-10-08-plugins/server.md)、[聊天交互](../2026-09-30-chat-interaction/plan.md)和[历史定位](../2026-09-30-message-search/plan.md)对照实际发行版。核对晨市与夜市、登录、侧栏、底部导航、抽屉、PWA 和各页权限。旧的长轮询、嵌套页面轮询与逐页串行取数不沿用。
- 市场按 Git 标签选版本，支持公开 GitHub 和可配置的自部署 GitLab，一插件一仓。BCS 能管理、审批、远程安装 BCN 插件。BCS 自身的插件另有宿主和安装目录。两类包不能互装。保留第三方登录和 Magpie 页面嵌入。
- 主线起点为 [BCN 3b312fca](https://github.com/yuchanns/bazaar-compute-node/tree/3b312fca496f06a39f491cf8ec1a930a368a7227)。已具备 [SpaceNet HTTP alpha.4](https://github.com/yuchanns/spacenet/tree/v0.1.0-alpha.4/contrib/http)、[BCN 会话与远程管理接口](https://github.com/yuchanns/bazaar-compute-node/pull/281)、[Starlink v2 已发布插件包](https://github.com/open-bazaar/plugin-bridge-starlink/releases/tag/v0.5.0-alpha.1)及[服务端插件打包规则](https://github.com/open-bazaar/release-bazaar-plugin/pull/2)。这些前置工作不代表 BCS 联调通过。

## 代码写在哪里

**沿用 [BCN 的服务分工](../2026-11-30-0.4-architecture/plan.md)。** 应用的状态、规则和调用顺序由 Lua 服务管理。阻塞 I/O、复杂的底层机制和有测量依据的性能热点才使用原生实现。先检查 [BCN 的启动与模块装配](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/bcn.go#L300-L361)、[Lua 启动服务](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/lua/service/bcn.lua) 和现成接口，避免复制一套运行时。

| 位置 | 实际职责 |
| --- | --- |
| `cmd/bcs/lua/service/` | 启停和服务编排，HTTP 监听，连接与会话，按电脑管理 bridge、请求和重连。 |
| `cmd/bcs/lua/lualib/` | 路由与中间件、登录、授权、页面和组件、语言和主题、订阅、会话目录与合群、审计处理、市场和插件生命周期。按服务持有状态，普通函数放模块，不为每个页面起一个 actor。 |
| `cmd/bcs/` 下的 Go 与内嵌资源 | 命令和进程生命周期、配置文件、静态资源、驱动与迁移、具名数据库操作、密码学原语、系统服务与升级所需的系统调用。原生层返回数据或操作结果，不接管页面、路由、审批和同步策略。 |
| BCS 在主仓的配套变更 | 仅接入工作区、CI 和发布流程。BCS 专用逻辑、测试和依赖不放进根 SDK、根 Lua 目录、`cmd/bcn` 或 `contrib`。只消费现有库，不改其接口和版本来迁就 BCS。 |

每个 PR 都核对目录差异和 Lua 的真实调用位置。每项新增 Go 能力都要说明已有接口缺什么、为何必须在原生层做、Lua 保留哪些决策。若理由是性能，附同负载下 Lua 基线、瓶颈位置、替换后的耗时、分配和并发影响。若没有这种依据，保留 Lua。这次同步补的节点只读信息由节点命令提供，BCS 的页面和展示规则仍全部留在 `cmd/bcs/`。

## 从 Skynet Web 项目借哪些做法

| 源码依据 | 在 BCS 中的落点与验证 |
| --- | --- |
| [wlua 路由组](https://github.com/hanxi/wlua/blob/49383c027fa4ea17e17f31ef5d327be14dfcfb84/lualib/wlua/routergroup.lua#L25-L94) | 启动时组合 Lua 路由与中间件。公开资源、登录后页面和节点升级分别处理。验证 GET、HEAD、缺失资源、授权失败后业务函数不会执行。 |
| [Meiru 的 Lua 视图和布局](https://github.com/skynetlua/meiru-skynet/blob/8e20477530ae2b61fc01252f1a0fc83159ff19b5/meiru/lualib/meiru/com/comrender.lua#L28-L53)与[升级分支](https://github.com/skynetlua/meiru-skynet/blob/8e20477530ae2b61fc01252f1a0fc83159ff19b5/meiru/lualib/meiru/net/handle_web.lua#L43-L90) | 页面正文和布局可组合，局部更新只渲染片段。升级后不再按普通响应收尾。复用 SpaceNet 的读写与升级接口，不搬旧网络栈。 |
| [skynet_fly 的连接清理](https://github.com/huahua132/skynet_fly/blob/616fc16cb450f8bc3cb8be68cfeab552a355e37f/lualib/skynet-fly/web/handle_web.lua#L47-L92) | 关闭只执行一次。用 Lua 5.5 生命周期管理和 `on_close` 处理写失败、主动取消、重复关闭和停机。用同端口 WS 实测本项目的分流。 |
| [skynet-admin 列表与详情](https://github.com/hanxi/skynet-admin/blob/1c194235a4c1f61b1faa2765c4df1fa00936e688/app/model/cluster.lua#L9-L88) | 列表合并本地配置和状态，详情按需查目标。每台电脑独立更新和恢复，不让一次失败触发[全部节点重载](https://github.com/hanxi/skynet-admin/blob/1c194235a4c1f61b1faa2765c4df1fa00936e688/app/lib/clustermng.lua#L188-L218)。 |
| [skyext 会话续接](https://github.com/hanxi/skyext/blob/46caed4896ec513e73ad13bd87f398b24f16c3a9/lualib/skyext/entity/session.lua#L219-L310) | 旧连接退出和新连接接管分开。恢复时先校准快照，再处理期间累积的变化。BCS 依赖实际的 sync 游标和批次确认，不给实时事件虚构重放能力。 |
| [firegraph 推送](https://github.com/mei-lun/firegraph/blob/1a0ee5155fe75d8eaf7bccc413efda0e12256b68/skynet/service/swt/agent/handle_firegraph.lua#L272-L305)与 [rank 异步写入](https://github.com/hanxi/rank/blob/0a8cc63995a95d37269304cd3bf20f21c5b01e77/app/rank/rank_proxy.lua#L88-L117) | 对照两种容易照搬的行为。单条更新不能触发重拉全部列表，写入请求入队也不能作为持久化成功的依据。分别数请求、验证提交前断线。 |

## 谁接请求，谁持有连接

```mermaid
flowchart TD
    W["浏览器"] -->|"页面、静态资源、API、SSE"| H[".bcs_http · spacenet.http.listen"]
    N["BCN · Starlink v2"] <-->|"同端口 /starlink/v2/ws"| H
    H --> P["Lua 路由、会话、资源授权和页面渲染"]
    H <-->|"每连接一读一写"| B["node_bridge · 每台电脑独立"]
    P -->|"目标节点 RPC"| B
    P -->|"首屏读本地"| D[".db"]
    B -->|"在线状态、审计、目录同步"| D
    B -->|"提交成功后发布"| E[".events"]
    E -->|"按权限分发给各标签页"| H
```

1. **Go 启动宿主。** 内嵌 Lua 服务，使用 `WithDisableOSFS()` 和 `WithContrib(sphttp.New())`。注册数据库、事件、密码计算和编解码能力。复用根模块的 `internal/db`、`internal/events`、`internal/lualib` 及独立子模块 `contrib/protobuf`。BCS 不启动一套 BCN，也不在命令中再起 Go HTTP 服务、挂 ServeMux、用 NewHandler 分流或自行升级 WS。网络底层的 Go 实现留在 SpaceNet 内。
2. **Lua 接入。** `.bcs_main` 启动依赖和 `.bcs_supervisor`，由后者管理每台电脑的 bridge。仅 `.bcs_http` 调 `require("spacenet.http").listen`。监听成功后完成旧在线状态清理，初始化完成前不接受节点登记上线。端口已占用时第二个进程退出，不能清空第一个进程的在线状态。停止时先停止接入，结束订阅和待决调用，关闭连接，再退出宿主。
3. **页面。** Lua 决定路由、登录会话、CSRF、资源授权、要读的数据和返回状态。核心页和常规扩展共用 Lua 声明式组件与 HTML 序列化。浏览器脚本处理焦点、手势、虚拟列表与局部更新，不决定资源权限。
4. **节点。** `.bcs_http` 在升级前校验节点凭据和子协议，拒绝时直接回 HTTP 状态。通过后调用 `res:upgrade`，协商 `starlink.v2`。按电脑分配的 `node_bridge` 负责会话代次、待决 RPC、超时与同步。WebSocket 的读写和关闭留在升级它的 actor，跨 actor 只传数据、连接标识和操作结果。[SpaceNet 校验连接所属 actor](https://github.com/yuchanns/spacenet/blob/v0.1.0-alpha.4/contrib/http/websocket.go#L645-L705)。
5. **数据。** BCS 使用自己的迁移记录和具名 `db.Op`，复用 [异步读写调度](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/internal/db/db.go#L122-L218)。同库写事务依序执行，读事务可并发。事务内不等网络或浏览器。凭据加密保存，密码计算离开 Lua 工作线程。节点凭据仅在登记时一次展示，日志和事件不回显秘密。按实际业务引入表和索引，三库用 `internal/dbtest` 复用测试环境。

## 从 Lua 页面到浏览器

以电脑列表为例。Lua 先查当前账号可见的电脑及其状态，页面函数组合布局、导航、列表和行。首次打开输出完整文档。电脑上线后，SSE 只通知受影响的订阅，复用同一行组件更新在线状态和相应徽标，不重新创建页面或重查所有电脑。

- 核心页面直接写 Lua 5.5 模块。首步只实现登录和电脑页实际需要的组件。共享的组件树描述内容，Lua 渲染器负责允许的标签、属性和按上下文转义。动态文本、属性和链接分开处理。普通扩展只能提交授权组件和本插件作用域的动作，不能向主文档注入任意 HTML 或脚本。复杂独立页面另走隔离嵌入。
- 不引入 Go 模板或第二套 Web 框架。可信站点样式、图标和脚本随二进制内嵌，Lua 选择语言、主题和组件。组件不查询数据库或发 RPC。只构造当前页需要的节点，按请求持有输出缓冲，避免跨协程复用在途对象和来回编码 JSON。
- 用同一组真实数据分开测完整页面、单行更新和慢浏览器下的并发请求。检查渲染会不会推迟同一 actor 的 WS 读写。出现问题先核查数据查询、全量重绘和复制，按实测决定是否把纯 Lua 渲染放到独立服务。只有定位到具体热点才讨论原生实现。

## 四个里程碑

[逐页操作与接口验收表](acceptance.md)覆盖 0.3 既有设计。图用于视觉对照，行为还需在真实浏览器和节点上验证。

### 一 · 看见一台真实电脑上线

**同一步补齐节点信息。** 0.3 的[电脑详情](../2026-10-08-plugins/server.md#机器信息)需要真实的节点数据。[HELLO.version](https://github.com/open-bazaar/plugin-bridge-starlink/blob/v0.5.0-alpha.1/client.lua#L340-L354) 是插件版本，[agent-activity.agents](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/lua/service/supervisor.lua#L868-L956) 只提供智能体信息。第一步按下列顺序联调，涉及不同仓库的改动分别提审。

1. 节点命令 `cmd/bcn` 复用 [WithRemote](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/bcn.go#L189-L198) 注册无参数只读 `node.info`。提供运行中的 BCN 版本、系统和架构、进程启动时间、采样时间、CPU 核数与占用、内存总量与已用、各挂载点的容量与已用。明确时间戳、字节数和百分比单位。系统调用放在节点侧，采样不阻塞其他方法。遵守调用截止时间，读不到的指标标明不可用。测试实际调用与当前二进制、操作系统读数一致。无 SDK 改动。
2. Starlink 在 [host_api](https://github.com/open-bazaar/plugin-bridge-starlink/blob/v0.5.0-alpha.1/plugin.toml) 仅增 `node.info`，沿用现有 RPC，按[方法级权限](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/cmd/bcn/internal/plugins/grant.go#L180-L190)审批。不改第一帧，不新增协议。覆盖升级后待批、同意后成功、旧节点未提供该方法。无需等正式发布才在临时 home 联调真实构建。
3. `cmd/bcs` 的 Lua bridge 握手完成后异步读取。每台电脑同时最多一条采样请求。页面有人查看且样本满 60 秒时合并刷新，无人查看不持续轮询。版本、系统、在线状态和资源读数各按自身来源显示。失败保留上次值及时间，首次无数据给出原因，不能误报离线或显示服务器自己的指标。旧连接结果不得覆盖新连接。

**建议的 `node.info` 返回字段**为 `version, system, name, release, machine, started_ms, sampled_ms, cpu{cores,percent}, memory{total,used}, disks[{mount,total,used}]`。用 `disks_partial` 标明存在无法采集的有效盘。版本取运行中命令的 `resolveVersion()`。进程启动用 Unix 毫秒，快照另记采样时间，容量用字节，CPU 使用率按 0 到 100 表示。节点可沿用已有的 `gopsutil/v4`。只返回监控所需字段，展示和汇总由 BCS 的 Lua 完成。

**磁盘汇总。** 电脑列表与手机卡片显示全部有效盘的平均使用率。建议用容量加权平均 `100 × Σ used / Σ total`，按原始字节求和，最后统一舍入。若两块盘分别用了 90/100 GB 和 90/900 GB，列表显示 18%，详情逐盘显示 90% 和 10%。详情按挂载点标注，切换挂载顺序不影响汇总。

- 只计可读、容量大于零的有效存储，过滤只读镜像等无关挂载。空结果显示不可用，部分失败时标明统计不完整。
- 同一份容量只算一次，如重复挂载、共享容量的 Btrfs 子卷。由节点按系统能确认的卷或存储池身份判定，返回已经去重的容量记录。不能仅凭容量与可用空间恰好相等合并两块独立盘，也不能将一块物理盘上的独立文件系统一概合并。
- 验收单盘、不同容量、同容量独立盘、重复挂载和无可用盘。以同一次节点快照对照详情与汇总。旧版节点或尚未批准权限时仍能查看连接状态，机器信息给出明确提示。

**PR 1　登录、电脑页、SSE、Starlink 同端口。** 独立 `cmd/bcs/go.mod` 加入 `go.work` 和 CI。交付 `bcs run`、管理员首次登录和退出、`bcs computer enrol`、电脑列表、撤销节点凭据和所需最小迁移。表只覆盖账户与会话、电脑、审计事件及其缺口和进度。机器信息按电脑缓存最近一次读数。浏览器会话和节点身份分开，首个写操作就校验 CSRF。第一步在列表和详情中展示电脑在线状态和机器读数并接收审计记录，不提前实现整套管理后台。

- 在临时 home 用已发布的 CLI 与插件验证基础链路，再用包含上述改动的真实 CLI 和插件包验证机器信息。先从两个已登录标签页分别连接 `/events`，再连接、断开、重连节点。核对数据库、SSE 事件和页面状态一致，未登录用户收不到事件。关闭一页后另一页继续更新。
- 明文同端口测 HTTP/1.1、h2c 与 WS。TLS 同端口测 HTTPS、HTTP/2 下的页面和 SSE、HTTP/1.1 Upgrade 的 WSS。无效节点凭据在 101 前返回 401 或 403，撤销凭据时已有连接收到 4001。正常停机和网络中断必须允许重连。
- 记录从启动到 `listen`、页面处理、`sse_start`、`upgrade` 的实际调用链和所绑定地址。做**反向验证**时，在仓外副本只关闭这一个监听，保持进程和其余服务存活，绕过缓存，用新 TCP 连接分别访问页面、SSE 和 WS。三条都应失败。恢复后重跑成功。只查 import、端口相同或杀掉整个进程都不足以证明。
- 真实节点产生审计事件，验证提交成功后才发 ACK、断开重发不重复入账。旧连接迟到退出不能把新连接标离线。重复启动占用相同端口不能影响在线电脑。暂不做聊天、市场和插件框架。

### 二 · 管理电脑和智能体

**PR 2　账户、权限和电脑管理。** 实现账户与角色、按资源分享、会话续期与失效、改密、设置、电脑改名、轮换令牌、删除和命令行管理。撤销权限后，旧页面、新请求、现存订阅和后台同步都应按新范围工作。用两个不同权限的账户验证资源可见性，含移动端退出、已打开的页面和已开始的操作。电脑列表读取本地状态，不等待节点。

**PR 3　智能体、配置和工作区。** 用 `agent-configuration.list/revision/inspect/add/edit/remove` 和 `agent-activity.agents` 对照 0.3 的列表、状态灯、详情、技能和配置。按连接与配置版本拒绝旧结果覆盖新状态。工作区用 `starlink-file.list/stat/read`，分别验空目录、文本预览、二进制下载、取消和超出节点能力时的提示。工作区路径和能力按实际节点授权验收。当前[节点端列目录](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/internal/hostio/files.go#L60-L102)一次读取整层，浏览器分页不能减少这次远端读取。用大目录实测，若阻塞交互，单列节点能力改进。

### 三 · 打开聊天，无需等所有电脑

**PR 4　会话目录、搜索与正文。** 按电脑、智能体和会话保存本地摘要。列表、角标、切换标签和订阅刷新从本地读取。空库先显示“正在同步”，没有完成同步的来源不能显示成零条。后台独立取当前页并补齐目录，先就绪的来源先展示。已有摘要时显示离线状态和最近同步时间。

- 后台用 [conversation.sync](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/lua/service/supervisor.lua#L958-L1033) 逐页增量更新。冷启动优先用 `conversation.conversations` 取当前标签第一页，按来源将增量摘要和 `next_cursor` 在同一事务提交，原样传回 `after_ms / after_thread_id / until_ms`。末页按[节点契约](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/internal/conversation/models.go#L56-L75)重读毫秒边界，以来源键去重。预取当前页不推进全量同步游标。断线、缺口和来源删除要核对受影响范围。
- 先按账号授权过滤，再按渠道及 `conversation_key` 合群。没有键的会话分开。按来源及消息版本去重，合群不扩大审批权限。列表用稳定顺序和唯一键翻页，避免逐行查权限。点击只读目标会话，最近页走 `timeline`，待审首条预览走 `history(limit=1)`。搜索后能定位原消息、向前向后翻页，实时更新保留筛选条件和滚动位置。
- 使用真实节点数据验证同一毫秒跨页、边界重放、同步中改动、离线重连、跨智能体合群。413 条和 501 条目录都要测首屏往返数，另测选中会话后连续翻页、搜索与订阅同时工作。

**PR 5　审批、提醒、附件、活动、用量与概览。** 恢复待审、同意、拒绝、撤销、自动回复和提醒查看，审核前复核目标归属。结果不明时先读回状态，避免重复提交。聊天附件走 `conversation.attachment` 按偏移读取，和工作区二进制协议分开。活动与用量按去重后的记录统计，缺口有提示。概览保留卡片排序与待处理事项，首屏只查本地。核对重复批次、断线、撤销分享、图片和多块下载，以及长列表下局部更新的范围。

### 四 · 安装插件，独立发布 BCS

**PR 6　BCS 插件宿主。** 安装目录为 `~/.bcs/plugins/`。仅接收 `kind="server"`，按既有 [package.py](https://github.com/open-bazaar/release-bazaar-plugin/blob/81ac18a554702bb74fbc14fcbdd188120f354f9a/scripts/package.py) 的 `subclass` 字段区分 `login / extension / theme / locale`。登录插件验证 GitHub 账户绑定及私有登录接入。扩展通过授权的页面、侧栏、概览、设置和 SSE 能力工作。复用第一步的 Lua 组件和渲染器，Magpie 等独立页面使用隔离 iframe 与明确的消息接口。服务端 Lua VM 的隔离不能替代浏览器隔离。主题与语言包只读数据，不执行 Lua。用实际包验证加载、卸载、权限回收、晨夜主题、窄屏和两端拒装错误类型。

**PR 7　市场和节点远程管理。** 由 BCS 的 Lua 服务经 SpaceNet HTTP 查询，节点执行包安装。同步交付 GitHub 与自部署 GitLab 的仓库发现、标签、Release、预发布版本、权限差异及安装结果。尊重实例地址、部署子路径和私有组。标签存在但无可用包时解释原因。页面展示与该目标及版本匹配的安装命令。市场先显示缓存，展开才取版本，避免逐仓串行查询。仓库发现与安装分开。不能从 `cmd/bcs` 导入同级命令的 `cmd/bcn/internal/plugins`。节点插件通过 [plugins.list / inspect / install / approve / remove](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/cmd/bcn/plugin_remote.go#L171-L441) 管理，升级复用指定版本的 install。审批绑定预览的权限摘要，安装后回读节点。BCS 插件只在服务器自身的插件目录执行安装。分别用真实公开仓和自部署私有仓验证发现到卸载。无私有测试实例时列为未验证。

**PR 8　安装、服务和升级。** 独立配置 `bcs system-service`、`bcs upgrade` 与 `cmd/bcs/v…` 发布流程，覆盖 Linux arm64。演练干净环境 `go install github.com/yuchanns/bazaar-compute-node/cmd/bcs@<版本>`、升级、失败恢复与保留配置。逐项对照 0.3 未完成的功能，处理后再申请发布。合入、打标签和部署分别确认。

## 并发与恢复约定

**连接和请求。** 每条 WS 一个读协程、一个有序写协程。连接通过 HELLO 后先回 HELLO_ACK，才允许发起 RPC。线上 `gen` 回显插件给出的值，服务端另用连接身份区分重启后重复的 `gen`。同一台电脑的替换、上下线和目录更新在每次等待返回后核对当前连接，旧连接退出只清自己的请求。不能持有全局锁等待数据库、WS 或浏览器。

页面操作经 `spacenet.call(bridge, "lua", "rpc", …)` 交给该电脑的 bridge，后者按连接和请求 ID 登记，交给 HTTP actor 排队发送。响应、超时、断线、客户端取消只有第一个能结束该请求。超时和取消发 `RPC_CANCEL`，晚到分片丢弃。协议时间是毫秒，`spacenet.timeout` 单位是 10 毫秒。控制帧和交互请求不能一直排在批量同步后面。队列需按实际字节量核算，打满时返回可识别的失败，避免只限条数却囤积大量数据。

**审计。** [Starlink 收到 HELLO_ACK 就开始上报](https://github.com/open-bazaar/plugin-bridge-starlink/blob/v0.5.0-alpha.1/client.lua#L231-L284)，因此第一步就要消费 `EVENT_BATCH`。读协程转交有序落库，按电脑、运行 ID 和真实事件序号去重。事件、缺口和进度一起提交后，按该批的 `run_id / seq_end` 回 `EVENT_ACK`。处理[仅有 dropped_count 的空批](https://github.com/open-bazaar/plugin-bridge-starlink/blob/v0.5.0-alpha.1/audit_buffer.lua#L113-L175)，不能按数组下标猜连续序号。写失败不确认，关闭失败会话以便重连重发。当前插件每批最多 128 条，按实际批次提交，无需凑满大批再确认。节点内存缓冲有界，活动流水允许跨重启有缺口。

**浏览器推送。** [现有事件服务](https://github.com/yuchanns/bazaar-compute-node/blob/3b312fca496f06a39f491cf8ec1a930a368a7227/internal/events/events.go#L80-L105)按 actor 地址和模式替换订阅。`.bcs_http` 只订一次 `bcs.`，在内部按账号、页面、资源分发。每条 SSE 用独立订阅 ID，处理协程在流存续期间保持运行，`res:on_close` 只清理对应订阅并唤醒等待者。慢标签合并可替代的状态更新，不能阻塞广播。首屏与订阅之间的变化用本地快照校准，重连只补当前范围。节点端 [SUBSCRIBE 会替换旧订阅](https://github.com/open-bazaar/plugin-bridge-starlink/blob/v0.5.0-alpha.1/client.lua#L160-L189)，按节点合并需求，不能让最后打开的标签覆盖之前的需求。实时事件只作更新提示。

**文件与消息大小。** 复用 `bcn.protobuf`，在 VM 内编译一次并复用编解码器，按 [Starlink 的 Frame 定义](https://github.com/open-bazaar/plugin-bridge-starlink/blob/v0.5.0-alpha.1/protocol.lua) 对照真实包互通。当前定义内嵌在插件里，构建不能依赖开发机的插件源码路径。用实际插件双向核对字段、版本、二进制内容和高位 uint64。单条 WS 消息 2 MiB，应用分片 256 KiB，插件接收的 RPC 参数合计最多 12 MiB。工作区单次读取目前最多 8 MiB。WS 读协程只分发 `STREAM_CHUNK`，独立 HTTP 请求协程按序写入浏览器。接收队列满、客户端断开、缺片或超时时只取消该请求，不能把半个文件标为成功。插件安装优先用节点可访问的仓库和版本。若走压缩包上传，按编码后的实际参数大小判断，不能把节点本地包上限当成桥接上限。

## 如何判断可以进入下一步

| 要回答的问题 | 需要提交的证据 |
| --- | --- |
| 入口走对了吗 | PR 1 的正反向结果、实际启动和请求路径、监听地址与协议。此后每轮重跑同端口用例，改入口时重做反向验证。 |
| 慢连接会拖住谁 | 两台真实 BCN，一台延迟响应，另一台打开详情。再暂停读取一个 SSE 和一个文件，同时在同节点发小型 RPC。记录正常与受阻两组的中位数、P95、失败数、队列字节和断开后残留。其他请求须在慢请求解除前完成。 |
| 首屏有多少往返 | 电脑、智能体、概览、聊天列表首屏等待的节点 RPC 为 0。分别记录页面触发的 RPC、后台同步 RPC、首个可用内容时间。空壳或加载提示不算可用内容。增加总页数不能增加首屏等待的往返。 |
| 查询会随数据规模失控吗 | 用真实分布比较 SQLite、PostgreSQL 17 和 MySQL 8.4 的迁移、执行计划、读写耗时和索引开销。覆盖列表、按会话定位、活动时间范围与同步写入并发。检查逐行查询和全量扫描。 |
| 用户能否完成原有操作 | 每步附 0.3 对照页、桌面 1440×900 与手机 390×844 的晨夜截图、真实操作结果和仍缺项。第三方集成无法实测时写明缺什么。 |
| 能否独立安装 | 工作区与 `GOWORK=off` 分开核依赖、构建和测试。新命令使用已可解析的模块版本，无本地 replace。验证 `CGO_ENABLED=0` 构建、独立运行、版本识别和三库 CI 真正进入 cmd/bcs。 |

实现方负责开发和自测，审查方从父版到提审提交独立复核。逐轮检查 Lua 资源生命周期、跨协程的对象所有权、已有接口复用、输入约定、性能与不必要的实现。用真实 MoeLua、BCN、Starlink 和浏览器验收，不加测试后门。CI、Codex、未关讨论、失败和跳过项分列。依次审查节点命令、Starlink 和 BCS，不把对其中一项的认可扩展到其余项目。由项目负责人最终确认合并。

**第一步完成条件**为真实电脑接入、机器信息、审计提交和两页联动全部通过，停掉 SpaceNet 监听后的反向验证也通过。任何一项缺失都要写明原因和修复归属，再对同一版重验。
