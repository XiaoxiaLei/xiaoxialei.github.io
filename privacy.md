隐私权政策 — Gmail Digest

隐私权政策 / Privacy Policy

Gmail Digest · 生效日期 / Effective date: 2026-12-05

一句话摘要 / Summary

Gmail Digest 是一个只在你自己的电脑上运行的命令行工具。它通过 Google Gmail API 以只读权限读取你的邮件，仅在本机完成解析、分类与摘要。它没有后端服务器，不收集你的任何数据，不向任何第三方传输、共享或出售你的邮件内容。

1. 我们收集哪些数据 / What data we collect

我们不收集、不上传、不存储任何由本工具产生的用户数据。本工具没有账号体系、没有遥测、没有分析脚本、没有广告 SDK，也没有任何形式的用户行为追踪。

工具运行时会在你自己的本地磁盘生成以下文件，用于支撑功能：

文件	内容	位置
token.json	OAuth 授权令牌（含 refresh token）	你的电脑，本地
credentials.json	Google OAuth 客户端 ID 与密钥	你的电脑，本地
digest_latest.json	结构化的邮件元数据、主题命中结果与正文片段	你的电脑，本地
报告/	每日摘要 Markdown 报告	你的电脑，本地
上述文件不会被本工具上传到任何服务器。它们的存在完全由你控制：你可以随时查看、移动或删除它们。

2. 我们如何使用数据 / How we use data

读取到的邮件内容仅在内存与本地文件之间流转，用于以下纯本地处理：

将每封邮件归入待办事项 / 研究更新 / 新闻更新三类；
依据关键词词族与期刊清单（UTD24、Nature / Science / PNAS 家族）为邮件打分；
抽取正文中的外部链接，便于生成带出处的摘要；
生成「总摘要」与「精选版」两份 Markdown 报告。
上述处理全部由本地 Python 脚本完成，不存在把内容发送给第三方模型或服务的环节。本工具不包含任何形式的远程 AI 调用。

3. 我们是否共享数据 / Do we share data

不共享。本工具不会把邮件内容或其任何衍生物出售、租赁、交换或以其他方式提供给第三方、广告商、数据经纪商或分析服务。

唯一的第三方交互是与 Google 本身的 OAuth 授权与 Gmail API 调用——这是读取你邮箱所必需的技术通道，遵循 Google 隐私权政策。除 Google 外，本工具不与任何第三方通信。

4. 请求的权限与明确不做的事 / Scopes and explicit non-actions

请求的 scope	权限含义
https://www.googleapis.com/auth/gmail.readonly	查看和下载你在 Gmail 中的电子邮件（只读）
这是本工具请求的唯一权限。本工具明确不会、也无法：

发送、回复、转发任何邮件（未申请 gmail.send / gmail.compose）；
删除邮件（未申请 gmail.modify / gmail.settings.basic）；
修改标签、星标或已读状态；
访问 https://mail.google.com/（完整邮箱访问权）；
访问 Drive、Contacts、Calendar 或任何其他 Google 服务。
5. 数据保留与删除 / Retention and deletion

本地报告与中间文件会一直保留在磁盘上，直到你主动删除它们；工具不会自动清理，以免误删你可能仍需查阅的研究材料。
要清除全部痕迹：删除 digest_latest.json 与 报告/ 目录即可。
要解除授权：删除本地 token.json，并前往 Google 账号权限设置 撤销本应用的访问权限。撤销后本工具无法再访问你的邮箱。
6. 安全性 / Security

授权令牌仅以本地文件形式保存在你的电脑上，不做加密是因为它需要被本地脚本读取；请确保你的电脑有登录密码与磁盘加密保护。
OAuth 授权采用 Google 官方的 installed-application 流程：你的密码只在 Google 的登录页面输入，本工具永远看不到也永远不保存你的密码。
本工具的 .gitignore 默认排除凭据与邮件数据文件，降低误提交到版本库的风险。
7. 适用年龄 / Children's privacy

本工具是面向研究者的个人效率工具，不面向儿童，且不收集任何可构成个人画像的数据。

8. 政策变更 / Changes to this policy

若本工具的功能、权限范围或数据处理方式发生变化，本页面会在生效日期处同步更新。

9. 联系方式 / Contact us

隐私相关问题、删除请求或安全反馈：dr.xiaoxia.lei@gmail.com

10. English summary

Gmail Digest is a command-line tool that runs entirely on your own computer. It reads your mailbox through Google's official Gmail API using the read-only scope gmail.readonly, then classifies, scores and summarizes messages locally.

No data collection, no upload, no sharing. There is no backend server, no database, no telemetry and no third-party service in the processing path. Email content never leaves your machine: it exists only in memory and in local JSON and Markdown files that you can inspect and delete at any time.

The only third-party interaction is with Google's own OAuth and Gmail API endpoints, which is technically required in order to read your mailbox. No data is shared with any other party.

Gmail Digest · 本地优先的 Gmail 摘要工具 · 遵循 Google Gmail API 服务条款与 Google API 服务条款
