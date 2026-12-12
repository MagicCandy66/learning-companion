# Learning Companion · AI 学习伙伴

> Leave curious, not exhausted. / 带着好奇心离开，而不是精疲力竭。

A reusable AI skill for evidence-informed, time-boxed learning. Turn topics, articles, podcasts and videos into structured understanding, practical application and optional English practice.

**Version:** v0.5.4 · Public beta candidate

## What it does

- Bilingual learning maps and observable learning outcomes.
- Curated, accessible sources and a focused synthesis or selective reading route.
- Transcript-first learning with verified links, chapter summaries and timestamps where available.
- Low-pressure recall, teach-back and corrective feedback.
- Separate knowledge and optional language outcomes; stop when the learner is tired.
- Optional Notion learning notes, with authorization and a mobile-friendly layout.

## Quick start

1. Download the plugin ZIP from the repository's **Releases** page (once the maintainer publishes it).
2. In ChatGPT on the web, open Plugins > Add ZIP file, if available, and import the ZIP. Complete installation if prompted.
3. Select Learning Companion in a new chat and try:

```text
Help me understand the Pyramid Principle and apply it to a business presentation. I have 10 minutes.
```

For an article, podcast or video, provide its link and a learning question. You can also ask for an optional English vocabulary track. Notion is optional; use your own authorized connection and destination, or request a Markdown note.

If ZIP import is unavailable, use `skills/learning-companion/SKILL.md` as instructions in a conversation or in a compatible skill-enabled environment. This fallback does not guarantee the same installation or tool capabilities.

## 中文使用说明

这是一个帮助你真正理解、记住并应用知识的 AI 学习工作流，不只是文章总结器。默认学习时间约 15–20 分钟，可要求 5–10 分钟快速导读。输入一个主题、文章或视频链接即可开始；英文词汇练习和 Notion 归档均可选。

示例：

```text
用 Learning Companion 帮我学习金字塔原理，并结合商业汇报举例。我只有10分钟。
```

如果你已导入插件，后续更新通常需要重新下载并按平台提供的方式更新或导入新版；ZIP 副本不会自动同步作者的更新。请勿上传个人 Notion 地址、聊天记录、凭据或无权公开的原文。

## Project layout

- `plugin.json`: plugin manifest
- `skills/learning-companion/SKILL.md`: reusable skill instructions
- `CHANGELOG.md`: version history
- `TESTING.md`: lightweight acceptance tests

## Beta status and feedback

The creator reports successful private installation. General compatibility, independent-user outcomes, measured time savings, and delayed retention remain unverified. Access to web sources and external tools depends on the user's environment and permissions. The skill is not a guarantee of accuracy or learning outcomes.

Please use GitHub Issues to report a useful outcome, a failure, excessive learning burden, or an installation problem. Include the prompt, expected versus actual behaviour, platform, and version. Remove private details before posting.

## License

The maintainer must select a license before describing this repository as open source. Public visibility alone is not an open-source license.
