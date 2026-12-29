# Bazaar 在 dsh Web 里的界面

[先看可行性分析](feasibility.md) · [阅读实施计划](plan.md) · [插件图片与发布](market.md) · [BCS 功能对照与切换验收](coverage.md)

**建议从 BCN 安装，用户自行启动 dsh Web。** 聊天和管理两个包可独立选择，分别通过 WebSocket 连接。已验证预置扩展和 patch 后直接运行 `dsh web` 就能打开面板。插件随 BCN 启动时自动写入、真实数据和远程市场仍待实现。

本目录收录 61 张截图。使用官方 dsh Web 0.4.0-rc.1、Node 24.24.0 和独立配置加载本地 dsh-bazaar-preview 0.1.2，在 Chromium 中实拍。桌面为 1512 × 960，窄屏为 390 × 844 和 320 × 740。窄屏通过浏览器触控视口验证。

![市场预览](screens/market.png)

实际验证过面板加载、原生侧栏收展、九项导航、八张自定义图片、首字占位、图片加载失败、全局搜索、详情、窄屏和深色面板。还在示例界面操作了 dsh 发言、其他三种渠道只读、模拟更新批准、离线禁装和创建智能体。

**实拍范围限于宿主和面板。** BCN 侧使用内存演示数据，安装、登录、配对、授权和收发均未接通真实节点。刷新后重置。原生 dsh 插件管理仍是宿主本身的功能。图中没有使用模型。

## 1　入口和观察

[dsh原生插件管理](screens/host.png) · [总览](screens/overview.png) · [面板深色模式](screens/dark.png) · [全局搜索](screens/search.png) · [用量](screens/usage.png) · [动态](screens/activity.png) · [动态详情](screens/log.png) · [原生侧栏收起](screens/sidebar-collapsed.png)

## 2　会话与审批

[dsh群聊](screens/chat.png) · [Telegram只读记录](screens/readonly.png) · [会话内搜索](screens/find.png) · [新建会话](screens/newchat.png) · [提醒](screens/remind.png) · [待处理](screens/inbox.png) · [联系人审批](screens/review.png)

## 3　新版插件市场

[电脑与目录](screens/market.png) · [升级权限差异](screens/permissions.png) · [首次安装授权](screens/install.png) · [已安装](screens/installed.png) · [指定仓库和本地包](screens/import.png) · [来源管理](screens/sources.png) · [管理桥插画](screens/bridge.png) · [运行时筛选](screens/harness.png) · [待批准](screens/pending.png) · [离线电脑](screens/offline.png) · [深色面板](screens/market-dark.png) · [全局搜索插件](screens/art-search.png) · [图片加载失败](screens/bad-image.png)

## 4　智能体

[智能体列表](screens/agents.png) · [详情](screens/agent.png) · [工作区](screens/workspace.png) · [技能与用户](screens/skills.png) · [MCP](screens/mcp.png) · [额度](screens/quota.png) · [渠道和运行时](screens/config.png) · [分享](screens/share.png) · [创建智能体](screens/newagent.png) · [绑定渠道](screens/channels.png) · [选择运行时](screens/runtime.png) · [确认配置](screens/confirm.png)

## 5　电脑

[电脑列表](screens/nodes.png) · [新电脑配对](screens/enrol.png) · [资源与在线状态](screens/node.png) · [电脑分享](screens/nodes-share.png)

## 6　设置与登录

[外观](screens/settings.png) · [账户与安全](screens/security.png) · [账户列表](screens/accounts.png) · [角色与授权](screens/roles.png) · [登录方式](screens/oauth.png) · [GitHub设置预览](screens/oauthsetup.png) · [登录页预览](screens/login.png)

## 7　窄屏

[总览](screens/m-home.png) · [会话列表](screens/m-list.png) · [群聊](screens/m-chat.png) · [会话信息](screens/m-info.png) · [其他渠道只读](screens/m-readonly.png) · [市场](screens/m-market.png) · [更新审批](screens/m-approve.png) · [320 像素市场](screens/m-320.png) · [320 像素审批](screens/m-320-upgrade.png) · [320 像素总览](screens/m-320-home.png)

## 图片来源

导航和操作图标取自 [Lucide](https://lucide.dev/)。Bazaar 标记来自 [BCS 模板](https://github.com/open-bazaar/contrib-server)。管理桥使用本次绘制的落日大桥。dsh、飞书和企业微信来自 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/tree/a27af8b2726eccfcbdbffc1c79b5100248bb81bc)。Codex、Claude Code 与 Antigravity 取自 [Lobe Icons](https://github.com/lobehub/lobe-icons) 的 @lobehub/icons-static-png 2.13.0。[Telegram 图片](https://telegram.org/img/t_logo.png)使用[官方品牌素材](https://telegram.org/press)。商标归各权利人，示例不表示官方发布或背书。
