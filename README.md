# 和openai的年度报告

生成今年和 ChatGPT 对话的年度报告。可以只统计 ChatGPT，也可以加上同账号的本机 Codex 记录，暂不支持仅codex对话。

<p align="center"><img src="docs/preview.jpg" width="660" alt="对话年册封面和日常集邮册，使用虚构数据"></p>

[查看十页总览](docs/overview.jpg) · 图中均为虚构数据

## 适合谁

平时会较多使用chatgpt和codex，最好整年都有一定的使用记录，并且对话数量在100以上，话题不是长期单一的，不然部分报告可能会没什么内容，影响整体生成质量。报告生成需要使用codex，目前仅支持Windows端。

## 怎么用

### 1. 导出 ChatGPT 数据

打开 ChatGPT → 头像 → 设置 → 数据控制 → 导出数据。收到通知后下载原始 ZIP，无需解压。导出最长可能要等 7 天，下载链接 24 小时内有效。[官方导出说明](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)

### 2. 在 Windows 版 Codex 里安装并生成

**用 GitHub 链接安装**  
把 ChatGPT 导出 ZIP 发到 Codex，再复制下面这段话。

> 请从 https://github.com/Sici8023/chat-annual-report/releases/tag/v1.0 的 Assets 下载并安装对话年册 Skill。用我上传的 ChatGPT 导出包，在当前对话中生成我的 2026 年报。

**手动下载 ZIP**  
如果 Codex 下载不了，打开 [v1.0 发布页](https://github.com/Sici8023/chat-annual-report/releases/tag/v1.0)，在 **Assets** 下载发布者上传的 Skill 安装 ZIP。把安装包和 ChatGPT 导出包一起发给 Codex，再复制下面这段话。

> 请安装我上传的对话年册 Skill，用原始导出包在当前对话中生成我的 2026 年报。

### 3. 选择统计范围

Codex 会问你选哪一种。回复 **1** 只统计 ChatGPT，回复 **2** 加入本机同账号的 Codex 记录（含归档）。生成后会得到十张单图、总览和长图。

## 额度与隐私

用 Plus 账号的 Sol 模型测试结果如下：约 600 个新对话、3,150 条用户消息，从安装到首次完整出图约用了 6% 的五小时额度和 1% 的周额度。实际用量会随聊天记录的数量、长度和所用模型波动，建议在额度比较充裕的时候试。

统计和出图在本机完成，Codex 会读取生成报告所需的聊天片段，定稿也会保存在本机。年报展示的是统计和概括后的内容，不会直接贴聊天原文，但可能会提到具体话题，所以如果要分享社交媒体的话还是建议先自查一遍，确保没有不想分享的话题。

这是个人自制的 Codex Skill，不代表任何 openai 年度总结。
