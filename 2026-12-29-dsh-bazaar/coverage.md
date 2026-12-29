# BCS 逐页对照与切换检查

[实施计划](plan.md) · [安装与连接](feasibility.md) · [市场与图片](market.md) · [界面索引](README.md)

以已安装的 BCS 0.3 页面、路由和交互为基线。下面列出各项功能在 dsh 的去处和正式验收时要做的操作。表内链接展示设计状态，**所有连接真实 BCN 的验收仍待执行**。对其他渠道只读、停用原服务端插件安装入口是本次迁移的明确边界。

## 日常使用

| 原入口 | dsh 中的位置 | 正式验收 |
| --- | --- | --- |
| 总览、卡片排序 | [总览](screens/overview.png) | 改日期范围、排序和显隐，重新登录后保持选择。待办、在线电脑、运行中智能体、趋势和动态能跳到对应对象 |
| 会话列表、关注、未读 | [会话](screens/chat.png) | 跨电脑和智能体筛选，区分私聊、群聊、话题和渠道。未读、标记、置顶或关注状态在刷新后保持。加载更早消息不跳位 |
| 会话正文、附件、失败记录 | [dsh 消息](screens/m-chat.png)及[会话信息](screens/m-info.png) | 新建对话、引用、草稿、图片预览、文件下载、失败提示和重试。长消息、附件、后台回复、断线重连均按原会话归属 |
| 其他渠道消息 | [只读历史](screens/readonly.png) | 在授权范围读正文、上下文和附件。没有写入、引用发送、转发或重试入口。切回已绑定 channel 的 dsh 会话才恢复对应草稿 |
| 搜索与定位 | [全局](screens/search.png)、[会话内](screens/find.png) | 关键词定位旧消息并加载前后文。结果按角色过滤，搜索旧链接不恢复已撤销的读取权 |
| 联系人审核、撤销、提醒 | [待处理](screens/inbox.png)、[审核详情](screens/review.png)、[提醒](screens/remind.png) | 同意、拒绝、撤销、已处理和重复点击有确定结果。提醒能查看、创建、修改和取消。限定目标为允许发言的 dsh 会话，不跨渠道转送 |
| 动态、执行记录、输出 | [动态流](screens/activity.png)、[详情](screens/log.png) | 查看今天、实时、电脑及智能体明细，按时间和事件过滤，展开输出，错误可定位。续传没有重复或缺口 |
| 用量、趋势 | [用量面板](screens/usage.png) | 按时间、电脑、智能体和模型核对输入、输出、缓存与合计。明确统计时区，同一范围与总览和明细相符 |

## 管理与安装

| 原入口 | dsh 中的位置 | 正式验收 |
| --- | --- | --- |
| 电脑注册、列表、详情 | [电脑](screens/nodes.png)、[配对](screens/enrol.png)、[资源](screens/node.png) | 配对、过期重试、改名、在线与资源、关联智能体、分享、移除。移除前列出受影响的依赖。离线与无权限分别提示 |
| 智能体列表、工作状态 | [列表](screens/agents.png)、[详情](screens/agent.png) | 查找、分页、状态、启停、活动、最近对话、配额和移除。列表刷新不丢筛选。操作失败回读真实状态 |
| 新建与编辑 | [基本信息](screens/newagent.png)、[渠道](screens/channels.png)、[运行时](screens/runtime.png)、[确认](screens/confirm.png) | 选择目标电脑、名称和工作区，绑定渠道及运行时，确认前可返回改值。重复提交不会创建第二个智能体 |
| 工作区与执行配置 | [文件](screens/workspace.png)、[技能](screens/skills.png)、[MCP](screens/mcp.png)、[额度](screens/quota.png)、[配置](screens/config.png) | 目录、条目、文件查看和原有文件操作逐项核对。技能、MCP、允许用户、额度、渠道、运行时排序和选项写回实际配置，保留已有用户选项 |
| 资源分享 | [智能体分享](screens/share.png)、[电脑分享](screens/nodes-share.png) | 服务端检查所有者、被分享者、角色和具体资源。授权后只可见对应范围，撤销时已打开的列表、文件和订阅同步失效 |
| 市场目录、目标、索引 | [发现](screens/market.png)、[来源](screens/sources.png)、[本地和仓库](screens/import.png) | 保留选择电脑、刷新、添加或移除来源、搜索、查看说明和版本。默认来源为 GitHub Releases，支持本地 ZIP。原 BCS 服务端包不混入 BCN 市场，[dsh 原生管理](screens/host.png)仍可查看宿主扩展。插件随 BCN 启用时写入 Bazaar 扩展和 patch |
| 包、实例、操作进度 | [已安装](screens/installed.png)、[详情](screens/bridge.png)、[待批准](screens/pending.png) | 查看来源、版本、适配性、依赖说明、配置、实例启停、错误和进度。区分安装与启用，实例变更回到相应绑定。更新、待批准、撤销选择、卸载遵循节点能力，未支持的操作说明原因 |
| 外观与语言 | [设置](screens/settings.png)、[深色面板](screens/dark.png) | 跟随宿主、浅色、深色和语言切换，刷新后保留。日期、数字、错误提示和键盘焦点一并验收 |
| 登录、个人安全、账户 | [登录](screens/login.png)、[安全](screens/security.png)、[账户](screens/accounts.png) | 初次管理员、登录、退出、密码修改、账户资料与状态、注册开关、会话失效。dsh 访问权本身不等于 BCN 管理权 |
| 角色、登录方式 | [角色](screens/roles.png)、[登录方式](screens/oauth.png)、[GitHub](screens/oauthsetup.png) | 创建和编辑角色、设默认、授权、撤权和删除。保留原登录选择，验证第三方登录回调、取消和失败恢复，保留管理员恢复途径 |

## 切换前的真实演练

1. **核对身份和数据归属。** 选隔离的 dsh Web 和 BCN 目录，导出旧系统资源清单。先做只读清点，记录账号、电脑、智能体、联系人、群组、话题、附件、角色、分享及每个来源的最后同步位置。原节点仍拥有的消息按 ID 关联，不重复导入。
2. **区分需迁移与已由节点保存的数据。** 旧 BCS 独有的账号关系、角色、授权和偏好保留来源 ID，导入支持重跑。旧附件与历史如不能直接关联，先做可检索的只读归档并注明缺口。不能证明所有权的记录单列处理，禁止默认授予访问。旧版服务端插件按用途逐个核对，不能把 Python 包直接装进 BCN。
3. **三种安装组合分别验收。** 只有 channel、只有 bridge、两者都有。双装覆盖两种顺序。按[安装验收](feasibility.md)核实 Web 关闭时能完成安装、用户启动后独立连接、部分卸载、最后移除和写入失败重试。使用真实 dsh 与真实 BCN，保留每项通过、失败、未执行的结论。测试中使用独立临时库和获准的测试账号，记录脱敏后的目标、实际收据、时间和操作结果。公共插件测试跟随项目的 v0 工作流。
4. **演练日常故障。** 同一请求重复提交、断线后不确定是否成功、升级管理桥导致连接重启、目标电脑离线或权限被撤回。重连后先按请求 ID 和实际版本确认。卸载唯一管理桥前说明连接将终止并给出本机 CLI 恢复方式。
5. **演练恢复。** 核对角色和分享关系逐条一致，按来源比较记录数，抽查消息上下文、文件读取和用量总计。切回旧入口时核对试用期间新增数据，不覆盖新写入，不重复投递。未能解释的数据差异、越权可见、串台、重复发送或不可恢复均阻止停用 BCS。

## 设计基线

- BCS 基础包 `bazaar-contrib-server 0.3.0rc15`。同系列 overview rc5、conversation rc12、agent rc20、computer rc12、activity rc9、usage rc1、market rc3、access rc10、github rc2、management rc11。以各包安装版的页面模板和路由为核对材料。
- BCN 依据 [7b34e66](https://github.com/yuchanns/bazaar-compute-node/tree/7b34e66038d41e3d01e91127675104e492f39cdb)。dsh 依据 [a27af8b](https://github.com/deepseek-ai/deepseek-harness/tree/a27af8b2726eccfcbdbffc1c79b5100248bb81bc)，实际运行 dsh Web 0.4.0-rc.1。
