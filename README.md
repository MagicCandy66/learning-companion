# 🧭 Learning Companion · AI 学习伙伴

**Learn better, not just more.**  
让 AI 成为你的学习伙伴，而不只是信息总结器。

> Leave curious, not exhausted. 带着好奇心离开，而不是精疲力竭。

[![Version](https://img.shields.io/badge/version-v0.5.5-blue)](https://github.com/MagicCandy66/learning-companion/releases) [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE) [![Status](https://img.shields.io/badge/status-public%20beta-lightgrey)](https://github.com/MagicCandy66/learning-companion/releases)

[快速开始](#-快速开始) · [更新技能](#-已安装如何更新-learning-companion) · [使用案例](#-你可以学什么) · [保存学习笔记](#-把知识沉淀到自己的知识库) · [English guide](#-english-quick-start)

## 为什么需要 Learning Companion？

你是否也收藏了很多文章、播客和视频，却没时间认真学习？看完 AI 的总结，觉得自己懂了，过几天却记不起什么？想深入了解一个新领域，又不知道从哪里开始？

Learning Companion 是一套可复用的 AI 学习工作流（Agent Skill）。它把学习科学中的主动提取、反馈、间隔重访等方法融入学习过程，帮助你在有限时间里理解新知识、发现联系、尝试应用，并将收获沉淀下来。

| 普通 AI 问答常见体验 | 使用 Learning Companion |
| --- | --- |
| 给你一篇长总结 | 先建立知识地图，明确学习目标，再提炼核心知识 |
| 推荐许多资料，不知道先看什么 | 优先筛选少量高价值材料，给出精读或选择性收听路线 |
| 看完就结束，难以判断学会了什么 | 轻量主动回忆、纠正性反馈与实际应用 |
| 英语材料只能依赖翻译 | 可选双轨学习：理解知识，同时积累可迁移的英文表达 |
| 学习内容散落在聊天中 | 整理带来源、学习成果与重访线索的笔记 |

普通 AI 也可以做到这些；这个 Skill 的价值在于将方法封装成可重复使用的流程，让你不用每次重新设计 Prompt。实际效果取决于模型、工具权限、材料和使用方式。

## 🚀 快速开始

### 1. 安装 Skill（复制给你的 AI）

在支持技能创建或安装的 AI 平台中，打开可执行任务的对话，复制以下指令。建议先检查仓库内容，并仅安装你信任的技能。

```text
请从以下 GitHub 仓库安装 Learning Companion 学习技能：
https://github.com/MagicCandy66/learning-companion

核心文件：skills/learning-companion/SKILL.md

请读取完整的原始指令，按当前平台支持的方式创建或安装为可在新对话中长期调用的 Skill / Plugin，并保留核心工作流，不要只根据 README 生成一个简化版本。

如果需要我确认安装或授权，请引导我操作。如果平台不能自动安装，请说明原因，并指导我通过官方入口导入 SKILL.md 或相应安装包；不要把当前对话中临时读取文件当作安装成功。

完成后告诉我安装状态、如何在新对话中调用，以及如何验证是否成功。不要连接任何外部账户或写入外部知识库，除非我另行授权。
```

本页介绍 V0.5.5 的使用与更新方式。请在 [Releases](https://github.com/MagicCandy66/learning-companion/releases) 查看实际已发布的版本及对应安装包；仓库 main 分支可能比 Release 更新。若需要最新源文件，可使用 [SKILL.md](skills/learning-companion/SKILL.md)。

这是跨平台**安装请求**，不是所有 AI 都支持的统一安装命令。安装、联网和连接器能力由平台及账户权限决定。

#### 如果 AI 无法自动安装

| 平台 | 手动方式 | 当前测试状态 |
| --- | --- | --- |
| ChatGPT | 下载 [Releases 中的 ChatGPT 插件 ZIP](https://github.com/MagicCandy66/learning-companion/releases)，通过插件导入入口（若可用）或 Plugin Creator 创建私人插件，再按提示安装。 | 作者的私人插件已从 V0.5.4 原地升级至 V0.5.5，并核验文件；新版学习体验待测试 |
| Claude | Customize / 自定义 → Plugins / 插件 → Add marketplace / 添加市场 → 填入 `MagicCandy66/learning-companion` → 同步并安装 Learning Companion。 | 作者初步报告 V0.5.4 安装成功；新版同步与独立新对话验收待验证 |
| Gemini | 优先尝试在 Task 中发送上述指令；若不可用，进入 Customise → Skills → Create → Upload，导入 [SKILL.md](skills/learning-companion/SKILL.md)。 | 作者初步报告 Task 安装成功；新对话持久化与新版更新待验证 |
| 豆包工作 | 若当前版本支持新建或导入自定义技能，尝试发送上述指令，或通过官方入口导入 SKILL.md。 | 待验证 |
| 其他 AI | 下载 [SKILL.md](skills/learning-companion/SKILL.md)，按该平台的技能导入规范操作；没有 Skills 功能时可临时上传或粘贴完整指令。 | 取决于平台；临时加载不等于正式安装 |

官方参考：[ChatGPT 插件开发与封装](https://developers.openai.com/plugins/build/plugins) · [Claude 插件使用指南](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) · [Gemini 跨平台技能导入](https://support.google.com/gemini/answer/18977944)

安装完成后，在一个新对话里选中或调用 Learning Companion，尝试下面的指令，不要再次上传原文件。如果不能调用，请检查技能列表与启用状态。能安装并不意味着所有学习功能均已通过测试。

### 2. 开始第一次学习

只需要说你想学什么，或者发送一份材料。无需填写复杂表格或记住学习步骤。

```text
请使用 Learning Companion 帮助我学习。

我想学习：[填写一个主题，或粘贴文章、视频、播客链接，或上传材料]
我有：[10 分钟 / 20 分钟 / 自由安排]
我最想弄懂的是：[可选，填写一个问题；不知道也可以留空]

请引导我开始，优先提炼最有价值的知识，不要给我安排过多阅读或练习。
```

如果连主题都没想清楚，可以直接说：**「我第一次使用 Learning Companion，请告诉我可以怎么用，并引导我开始一次学习。」** V0.5.5 会给出轻量的首次使用菜单；已有主题或链接时直接开始，不需要先填写表格。

## 🔄 已安装？如何更新 Learning Companion

GitHub 是源文件仓库。更新仓库并不意味着所有 AI 平台中的已安装技能都会自动更新。请优先更新现有技能，不重复创建，也不要先卸载旧版本。

**通用更新指令（复制给 AI）：**

```text
请从 GitHub 更新我已安装的 Learning Companion 学习技能：
https://github.com/MagicCandy66/learning-companion
核心文件：skills/learning-companion/SKILL.md
目标版本：V0.5.5

请读取并核实源文件的版本，使用当前平台支持的方式原地更新已有技能，保留原有身份和配置，不创建重复技能。
如果需要安装包，请从 Releases 选择对应版本；如果目标版本尚未发布，或无法更新，请说明实际情况，并引导我手动替换。
完成后请核验技能管理中的实际版本或已加载文件，说明如何在新对话中调用。不要将临时读取或口头确认当成升级成功。
```

| 平台 | 更新方法 |
| --- | --- |
| ChatGPT | 使用对应版本的插件 ZIP，在 Plugin Creator 中明确要求更新原有私人插件；核验版本，不重复创建。 |
| Claude | 若已从 GitHub 市场安装，尝试市场自动同步或手动同步；检查插件的实际版本，必要时通过平台支持的更新方式处理。 |
| Gemini | 在 Task 中尝试通用更新指令；若无法更新，进入技能管理，使用可用的编辑或替换入口导入新版 SKILL.md。 |
| 豆包工作 | 在技能管理中尝试更新原技能；若无自动更新能力，使用可用的编辑或导入入口。此方式仍待实测。 |

升级后，在全新对话调用 Learning Companion，输入「我第一次使用 Learning Companion，请告诉我可以怎样开始学习。」检查是否出现轻量新手引导。然后给出一个明确主题，确认它能够直接进入学习，而不要求重复填写信息。版本核验与功能测试是两回事。

## 📚 你可以学什么

以下都是可直接复制给 AI 的示例；链接类案例替换成你实际想学的材料即可。

| 学习场景 | 可以这样说 | 预期学习产出 |
| --- | --- | --- |
| 探索陌生领域 | 我想了解行为经济学中的损失厌恶，只有10分钟。 | 知识地图、概念区别、核心资料、生活应用 |
| YouTube / B站等视频 | 帮我学习这个视频：[链接]。先找到可访问的逐字稿和重点章节，不需要我看完全片。 | 可核实的章节导航、重点片段、摘要、学习问题（若材料可访问） |
| Podcast / 播客 | 帮我学习这期播客：[链接]。我想弄懂作者关于记忆的观点。 | 节目资料、可用逐字稿、重点时间段、回忆与应用 |
| 文章 / 论文 / PDF | 帮我读懂这篇文章：[链接或附件]。区分主要论点、证据与局限。 | 导读、核心论证、概念澄清与证据检查 |
| 书籍 / 读书笔记 | 我正在读《思考，快与慢》，想理解锚定效应。请结合我上传的段落引导学习。 | 概念理解、针对实际阅读材料的提问与应用 |
| 职场技能 | 我想学习金字塔原理，并运用到商业分析与 PPT 汇报中。 | 专业方法、优质资源、可迁移的工作案例 |
| 英语与知识双轨 | 用这篇英文文章帮我学习心理学，同时积累3个地道的英文表达。 | 知识笔记、词汇搭配、可选英文复述和反馈 |

> 链接并不保证 AI 能访问全文。遇到登录限制、付费墙或缺少逐字稿时，Skill 应明确说明，并提供合法替代材料、选择性导读，或请你上传可使用的原文。

## 🗺️ 一次学习会如何进行？

```mermaid
flowchart TD
    A[学习主题 / 原始材料] --> B[知识地图与预期成果]
    B --> C[精选资料与核心导读]
    C --> D[理解与现实应用]
    D --> E[轻量主动回忆与反馈]
    E --> F[学习笔记与成果验收]
    F --> G[可选：日后重访]
```

**示例：学习如何记住读过的书**（流程示意，非固定输出）

- 学习地图：记忆与遗忘 → 主动提取 → 反馈 → 间隔复习 → 应用。
- 预期成果：能够区分重读和主动回忆，并设计一个适合自己的阅读后练习。
- 核心导读：精选可访问的资源，解释关键概念和研究边界。
- 轻量实践：试着用自己的话说明为什么看懂了不一定记得住；AI 根据实际回答反馈。
- 学习笔记：记录自己理解了什么、准备如何实践，以及仍未验证的学习目标。

默认估计15–20分钟；也可以指定5–10分钟快速导读，或30–45分钟深入学习。英文练习可选，累了就停，不必完成所有步骤。即时回忆成功不代表长期记忆已经形成。

## 📝 把知识沉淀到自己的知识库

学习结束后，AI 可以整理一份结构化笔记：知识地图、来源、关键发现、你的理解与实际应用、学习成果验收，以及可选的重访问题与英语表达。

**首次设置（可选）**：如果你的 AI 已经连接 Notion 或飞书/Lark，并拥有指定位置的写入权限，可以要求它在学习结束时同步笔记。

```text
请把本次学习笔记保存到我的 [Notion / 飞书] 学习知识库：
[粘贴我的页面、数据库、文件夹或知识库链接]

请先确认你能够访问并写入该位置，已有对应学习记录则更新，避免重复创建。保留资料来源、关键知识、我的实际学习成果与重访提示。

以后在你仍可访问此设置和工具的情况下，学习结束时优先按我的授权同步笔记。如果无法写入，请明确告诉我，并输出可直接复制的 Markdown 笔记。保存成功后请提供实际文档链接。
```

- **Notion**：V0.5.5 保留专门的学习工作台与笔记流程；作者曾在自己的环境中验证 Notion 写入。长视频可按权限与材料情况整理成带章节导航的学习页面。
- **飞书 / Lark**：可尝试利用平台现有且已授权的飞书文档连接器或 MCP 来执行上述保存请求。V0.5.5 已加入通用同步规则和飞书适配指引，但没有内置飞书连接器，实际写入、长期设置和权限仍需验证。没有可用的连接器时提供 Markdown，不会假称已同步。
- **没有连接器**：直接让 AI 输出 Markdown，复制到任何笔记工具。Skill 本身不附带外部账户凭据、连接器授权或后台同步服务。

## 🌱 English quick start

Learning Companion is an evidence-informed, reusable learning workflow. It helps you move beyond AI summaries towards understanding, recall, application and reusable learning notes. It accepts topics, articles, papers, books, podcasts, videos and practical skills.

**Install with your AI** — if the platform supports creating or installing skills:

```text
Install Learning Companion from https://github.com/MagicCandy66/learning-companion.
Read the complete skills/learning-companion/SKILL.md and preserve its instructions.
Use your platform's supported installation method and request confirmation if needed.
If installation is unavailable, guide me through importing the skill file or plugin ZIP.
Distinguish persistent installation from temporary use in this chat, and show me how to verify it in a new conversation.
Do not connect or write to external accounts without my separate authorisation.
```

**Start learning:**

```text
Use Learning Companion to help me learn [topic, link or uploaded material].
I have [10/20] minutes. Focus on [optional learning question].
Guide me through the most useful ideas without overwhelming me.
```

Try a podcast episode, a research paper, a new topic, a professional skill such as the Pyramid Principle, or an English article with optional vocabulary practice. Ask for an outcome-focused guide, accessible sources, a short recall exercise and practical application. You can stop at any time.

Save notes to Notion with an authorised connector, request a Feishu/Lark write using an available, authorized connector (new adapter guidance; untested), or export Markdown. The skill itself does not grant account access or guarantee synchronisation.

**Already installed?** Ask your AI to update the existing Learning Companion skill from the same repository to v0.5.5, without creating a duplicate. Verify the installed version and try a fresh conversation. If automatic updates are unavailable, use your platform's supported edit/import mechanism or a matching release archive. A GitHub commit does not automatically update every platform.

Install options: [ChatGPT plugin ZIP in Releases](https://github.com/MagicCandy66/learning-companion/releases) · Claude marketplace `MagicCandy66/learning-companion` · [portable SKILL.md](skills/learning-companion/SKILL.md). See the Chinese installation table above for platform-specific status; full cross-platform behaviour is not yet verified.

## 🧪 Public beta & feedback

This is an early public beta. The goal is to reduce total learning effort while preserving source quality, understanding and learner agency. Measured time savings, delayed retention and general effectiveness across independent users have not yet been established.

Have you tried it? [Open an issue](https://github.com/MagicCandy66/learning-companion/issues/new) with your platform, version, learning prompt, expected versus actual result, and what helped or felt burdensome. Please remove personal information and private material.

- [SKILL.md](skills/learning-companion/SKILL.md) — core workflow
- [CHANGELOG.md](CHANGELOG.md) — version history
- [TESTING.md](TESTING.md) — acceptance tests
- [Releases](https://github.com/MagicCandy66/learning-companion/releases) — published packages
- [MIT License](LICENSE)

Built through iterative human–AI collaboration and real learning experiments.
