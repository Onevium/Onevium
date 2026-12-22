# Release history / 版本记录

## 1.3.9

新增输入框伙伴、Claude Opus 5.6 和 Sonnet 5.6。内置浏览器可跟随 AI 光标、单独停止一个标签页的操作。修复子会话权限丢失、重复确认和 Codex 长任务提前超时等问题。

Meet the composer companion, try Claude Opus 5.6 and Sonnet 5.6, and follow or stop AI actions in a browser tab. Fixed lost child session permissions, repeated prompts and premature timeouts on long Codex tasks.

[中文更新与升级须知](releases/1.3.9.zh-CN.md) · [English release and upgrade notes](releases/1.3.9.md)

## 1.3.8

增强多级任务委派和子会话结果汇总，区分本机账号与 API 连接，新增 Qwen3-ASR 本地语音识别。修复重复执行和重启后模型选择丢失等问题。

Delegate work across nested sessions, review results together and check limits for supported local accounts. Added Qwen3-ASR dictation and fixed duplicate execution and lost model selections after restart.

[中文更新](releases/1.3.8.zh-CN.md) · [English release notes](releases/1.3.8.md)

## 1.3.7

**修订版**修复了已有预设连接看不到新模型的问题，模型设置优先展示当前推荐模型。已安装早期 1.3.7 的用户请重新下载安装包并覆盖安装。

**Revised build.** Model settings now show the current recommendation first on existing preset connections, including those with custom API addresses. If you already installed an earlier 1.3.7 build, download the installer again and install over it.

新增 GPT-6.3 Astra 和五档 API 推理强度。四个聊天平台可在退出应用后继续在本机收件。修复渠道误报在线、团队关系图遗漏子会话等问题，并改进 HTTPS 推送和切换会话时的 Git 状态检查。

Choose GPT-6.3 Astra with five reasoning levels through the API. Optionally receive messages from four platforms after quitting the app. This release also fixes stale channel status and missing child sessions in team diagrams, improves HTTPS push recovery and reduces Git scans when switching chats.

[中文更新](releases/1.3.7.zh-CN.md) · [English release notes](releases/1.3.7.md)

## 1.3.6

多仓 Git 推送、官方 Codex CLI 安装、对话回退、模型筛选、团队任务关系图和 Nano Banana 3。

Repository selection for Git pushes, official Codex CLI installation, conversation rewind, model filtering, team task diagrams and Nano Banana 3.

[中文更新](releases/1.3.6.zh-CN.md) · [English release notes](releases/1.3.6.md)

## 1.3.5

本机 CLI 账号和按服务选择运行方式、Windows 程序检查、会话活动视图、图片草稿、浏览器 Cookie 网站选择与存储明细。

Local CLI accounts and per-service chat engines, Windows program checks, conversation activity, image drafts, browser cookie site selection, and a storage breakdown.

[1.3.4 → 1.3.5 完整升级清单](releases/1.3.5.zh-CN.md) · [Complete upgrade notes](releases/1.3.5.md)

## 1.3.4

Live progress and task recovery, sidebar ordering, browser takeover and recording, Space and file previews, GPT-6.2, Gemini 4 and GLM-5.4, scoped vault approvals, desktop startup and background updates.

会话实时进度与恢复、侧栏排序、浏览器接管及录制、资料空间与文件预览、GPT-6.2、Gemini 4 和 GLM-5.4、限定范围的秘钥库授权，以及桌面启动与后台更新。

[Complete 1.3.3 → 1.3.4 upgrade notes](releases/1.3.4.md) · [1.3.3 → 1.3.4 完整升级清单](releases/1.3.4.zh-CN.md)

## 1.3.3

Space resources, discussions and version history; Fable 5.2, GPT-6.1 Terra and GPT Image 2.6; browser recordings and live hub confirmations. The separately installed Daily review Skill replaces fixed briefings with reports and lessons in Space plus optional scheduled tasks.

资料空间、关联讨论与版本历史；Fable 5.2、GPT-6.1 Terra 和 GPT Image 2.6；浏览器录制与快捷中心实时确认。单独安装的每日复盘 Skill 可把日报和经验保存到资料空间，并按需配置定时任务。

[English notes](releases/1.3.3.md) · [中文说明](releases/1.3.3.zh-CN.md)

## 1.3.2

Evidence-backed memory with a single memory library and markers in answers, browser identities with their own sign-ins and network routes, a menu-bar hub, conversation notifications and Dock shortcuts, scheduled database backups, Qwen and Xiaomi MiMo presets, and fixes for sign-in, replies, and cookie import. On macOS this update is installed manually; see the notes before you update.

有依据的记忆、统一的记忆库与回答中的记忆标记，拥有独立登录状态和网络线路的浏览器身份，菜单栏快捷中心，会话通知与 Dock 菜单，定时数据库备份，千问与小米 MiMo 预设，以及登录、回复和 Cookie 导入方面的修复。macOS 这一次需要手动安装，更新前请先阅读说明。

[English notes](releases/1.3.2.md) · [中文说明](releases/1.3.2.zh-CN.md)

## 1.3.1

Secrets and SSH hosts the AI can use by reference within your approval settings, one-time codes, a dedicated Images page with templates and styles, auto-compact timing, smoother replies, and fixes for channel approvals, Windows startup, updates, and drafts. See the notes before you update.

AI 按引用使用、按设置授权的秘钥库与 SSH 主机，两步验证码，带模板和风格的独立图像页，自动压缩时机，更顺滑的回复，以及渠道审批、Windows 启动、更新和草稿方面的修复。更新前请先阅读说明。

[English notes](releases/1.3.1.md) · [中文说明](releases/1.3.1.zh-CN.md)

## 1.3.0

A redesigned workspace, Git worktrees, rewind and branching from any reply, separate browser identities with saved passwords, image generation and editing in the conversation, usage insights, and per-category notifications. Upgrading is one-way; see the notes before you update.

全新工作区、Git 工作树、从任意回复撤回或分支、浏览器独立身份与已保存密码、会话内图片生成与修改、用量洞察，以及按类别设置的通知。升级后不可降级，更新前请先阅读说明。

[English notes](releases/1.3.0.md) · [中文说明](releases/1.3.0.zh-CN.md)

## 1.2.3

Per-request file change cards with preview and restore, a dedicated window for opening local files, smoother chat status and screenshots, clearer browser settings, and reliability fixes for usage records and channels.

每次请求的文件改动卡片（预览与恢复）、打开本地文件的独立窗口、更顺滑的聊天状态与截图显示、更清楚的浏览器设置，以及用量记录与频道的稳定性修复。

[English notes](releases/1.2.3.md) · [中文说明](releases/1.2.3.zh-CN.md)

## 1.2.2

File editing and document previews, persistent background work, child conversation grouping, scoped MCP controls, updated optional model presets, and improvements to browser control and multi-repository Review.

文件编辑与文档预览、持续后台工作、子会话归组、分范围 MCP 控制、可选模型目录更新，以及浏览器控制与多仓库 Review 改进。

[English notes](releases/1.2.2.md) · [中文说明](releases/1.2.2.zh-CN.md)

## 1.2.1

Theme-aware startup and sign-in, conversation markers and title organization, voice correction vocabulary, browser controls, and Claude Code plugin marketplaces. Includes changed optional-tool defaults.

跟随主题的启动与登录、会话标记和标题整理、语音纠正词汇、浏览器控制，以及 Claude Code 插件市场。包含可选工具默认行为变化。

[English notes](releases/1.2.1.md) · [中文说明](releases/1.2.1.zh-CN.md)

## 1.2.0

A major workspace redesign, conversation browser history, quieter form controls, compact agent progress, and improved conversation switching.

工作区界面重大更新，会话浏览历史、更克制的表单焦点、紧凑的 Agent 进度，以及会话切换性能改进。

[English notes](releases/1.2.0.md) · [中文说明](releases/1.2.0.zh-CN.md)

[Archived release notes](releases/archive.md) · [Earlier releases](https://github.com/Onevium/Onevium/releases) · [Home](README.md)
