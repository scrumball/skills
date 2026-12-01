# Scrumball Skills

[English](README.md)

让 AI 助手使用 **Scrumball 网红营销平台**：找网红、跟进建联任务、梳理与网红的往来邮件、查看使用统计与推广成效、管理网红资源、查看推广活动和审批。

在浏览器里用 Scrumball 账号登录授权即可，不需要 API Key。

## 使用前须知

- 需要 Scrumball 账号（公司主账号或子账号）。AI 能看到的数据跟随登录账号：主账号看全公司，子账号看自己的。使用统计需要会员有效；成员列表和排行需要主账号。
- AI 每调用一次工具都会消耗 Scrumball 调用额度：搜索 3 个，查看一个网红或一个会话 1 个，几分钟内重复同样的搜索不扣额度。
- 解锁网红邮箱会消耗解锁额度，扣了不退。装好 Skill 后，AI 会先告诉你要用多少额度，等你同意再解锁。
- 授权页上由你勾选允许 AI 做什么。想自己决定花额度或发邮件，就取消勾选 **「代你消耗额度解锁网红邮箱与受众分析」**、**「代你新建成效追踪与贴文追踪」** 或 **「代你回复和发送建联邮件」**。AI 回复的邮件默认要你在 Scrumball 确认后才发出，除非你在确认页打开自动发送。之后想改，重新登录授权即可；如果没生效，对 AI 说「修复 Scrumball 连接」。

## 安装

### Claude Code

两种方式二选一，不要同时装。

**插件（推荐）**：Skill 和 Scrumball 连接一起装好。

```
/plugin marketplace add scrumball/skills
/plugin install scrumball@scrumball
```

重启 Claude Code 后输入 `/mcp`，选择显示为 `plugin:scrumball:scrumball` 的服务，点 **Authenticate**，浏览器会打开登录页面。

**只装 Skill**：按下一节操作。

### Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot 等支持 Agent Skills 的 AI 助手

需要 Node.js 18 或更高版本。

```bash
npx skills add scrumball/skills -g
```

`-g` 表示装到当前用户下，在任何目录打开 AI 都能用。如果询问装到哪些助手，选你在用的即可。

装好后直接问 AI 和 Scrumball 有关的问题，例如「今天有哪些网红回信需要我处理？」。第一次使用时，`scrumball-connect` 会征求你的同意，把 Scrumball 接入当前助手，并告诉你怎么登录。Claude Code 里：重启 Claude Code，输入 `/mcp`，选择 `scrumball`，点 **Authenticate**。

### Claude.ai 与 Claude Desktop

1. **添加连接器**：**Customize → Connectors → + Add → Add custom connector**，名称填 `Scrumball`，地址填 `https://api.scrumball.ai/mcp/server`，然后点 **Connect** 登录。Team / Enterprise 套餐由 Owner 在 **Organization settings → Connectors** 添加，成员各自点 **Connect**。
2. **上传 Skill（推荐）**：Skill 会引导 AI 正确使用，包括解锁邮箱前的额度确认。
   1. 在 **Settings → Capabilities** 打开 **Code execution and file creation**。
   2. 下载本仓库（**Code → Download ZIP**）并解压。
   3. 在 `skills` 文件夹里，把各文件夹分别单独压缩（Mac：右键 → 压缩；Windows：右键 → 发送到 → 压缩(zipped)文件夹）。每个 zip 里要包含文件夹本身，例如 `scrumball-creators/SKILL.md`。
   4. 逐个在 **Customize → Skills → + → Create skill → Upload a skill** 上传。

### WorkBuddy、Trae、CodeBuddy 等国内 AI 助手

这些助手里的叫法各不相同：WorkBuddy 叫「连接器」，Trae、CodeBuddy 等叫「MCP」或「MCP 服务」。做法都一样：添加一个远程服务，然后用浏览器登录 Scrumball。

**WorkBuddy**：在连接器市场搜索 **Scrumball** 安装，按提示在浏览器里登录。搜不到时用自定义连接器手动添加，填法见下一段。

**其他助手**：在 MCP / 连接器设置里添加一个远程服务：

| 项 | 填写 |
|---|---|
| 名称 | `Scrumball` |
| 类型 / 传输方式 | Streamable HTTP（有的写作 HTTP 或远程） |
| 地址 | `https://api.scrumball.ai/mcp/server` |
| Token、API Key、请求头 | 留空 |

保存后助手会打开浏览器登录页，用 Scrumball 账号登录并授权即可。

如果设置里只能填 Token / API Key、保存后不会打开浏览器登录，说明这个助手还不支持浏览器登录授权，暂时无法接入 Scrumball。Scrumball 不提供 API Key。

如果助手支持 Agent Skills，接好后再运行 `npx skills add scrumball/skills -g` 装 Skill。没装 Skill 也能用，装了 AI 会用得更准。

### 确认装好了

问一句「我还剩多少解锁额度？」，AI 能答出你的数字，就说明已经连上。

## 更新

| 安装方式 | 更新方式 |
|---|---|
| Claude Code 插件 | 在终端运行 `claude plugin marketplace update scrumball` 和 `claude plugin update scrumball@scrumball`，然后重启 Claude Code |
| `npx skills add` | `npx skills update` |
| Claude.ai 上传 | 重新上传新的 zip |

## Skill

| Skill | 用途 |
|---|---|
| `scrumball-connect` | 接入 Scrumball、登录授权、授权问题排查 |
| `scrumball-creators` | 找网红、评估网红、存入收藏夹、解锁联系邮箱 |
| `scrumball-outreach` | 建联任务、建联数据看板、消息工单（与网红的往来邮件） |
| `scrumball-stats` | 按成员或全公司的使用统计、排行、趋势、消费与剩余额度 |
| `scrumball-tracking` | 成效报告与贴文追踪，只读 |
| `scrumball-resources` | 查询与添加网红资源；授权后更新标签、备注、状态和自定义字段 |
| `scrumball-campaigns` | 推广活动与网红合作记录；外部客户端只读 |
| `scrumball-approvals` | 推广活动审批单与流程；外部客户端只读 |

## 可以这样问

- 「帮我在 TikTok 上找 20 个美国美妆博主，粉丝 5 万到 50 万。」
- 「今天有哪些回信要我处理？超时没回的排前面。」
- 「『夏季上新』这个任务里，哪些网红报了价？」
- 「最近 30 天建联效果怎么样？」
- 「我还剩多少解锁额度？」

AI 可以搜索网红、存入收藏夹，经你同意后解锁邮箱；授予 `resource:write` 权限后可添加和编辑资源记录。外部客户端的建联、统计、追踪、推广活动和审批工具只读。

## License

MIT
