![Photo2Memory](./assets/photo2memory-banner.png)

# Photo2Memory

**把值得记住的照片做成作品。**

Photo2Memory 收集并验证以真实照片为输入的 AI 创作 Skill，帮助你把旅行、看展和日常生活中的重要时刻，重新做成纸刊、海报、抽象视觉、超现实影像或记忆三联画。

> Turn meaningful photos into lasting creative works with AI.

## 先选一条路径

- **想开始创作**：从下表选择一种形式，进入 Skill 卡查看使用条件和原始项目或提示词。
- **想判断是否适合自己**：先看卡片的输入、输出、案例和验证状态；5 项外部方法已完成来源核验，照片拓印海报提供两版可复制提示词和一份实拍拼版案例。
- **想贡献实践**：使用 [Skill 卡模板](templates/skill-card.md)，按 [共建说明](CONTRIBUTING.md) 提交输入条件、结果与失败情况。

本仓库不是统一插件包。外部方法按原项目使用；标有「可复制提示词」的卡片可上传照片后直接试用。

## 从一张照片开始

1. 选择一张或一组对你重要的照片。
2. 根据想要的创作形式选择一个 Skill。
3. 保留输入和输出，完成一件可以展示、保存或分享的作品。

## 当前 Skills

| # | 创作形式 | 输入 | 可以获得的结果 | Skill |
|---|---|---|---|---|
| 01 | 摄影纸刊 | 一张或一组生活照片 | 有连续叙事的摄影纸刊或纸本插画 | [Gathered Scenes Zine](./skills/gathered-scenes-zine.md) |
| 02 | 极简海报 | 照片、主题或情绪 | 留白克制的 Zine 海报 | [GC Minimal Zine Poster](./skills/gc-minimal-zine-poster.md) |
| 03 | 抽象视觉 | 一张具有空间和色彩关系的照片 | 原片与抽象记忆面板 | [Photo Abstract Editorial](./skills/photo-abstract-editorial.md) |
| 04 | 超现实影像 | 旅行、街头或人物纪实照片 | 保留真实关系的超现实场景 | [Reality Restaged](./skills/reality-restaged.md) |
| 05 | 记忆三联画 | 一张旅行照片 | 所见、事实与余忆组成的纵向三联画 | [Starryear Threefold Memory](./skills/starryear-threefold-memory.md) |
| 06 | 照片拓印海报 | 一张主体结构清楚的照片 | 上半保留原片，下半重构单一抽象标识 | [Skill](./skills/photo-rubbing-poster.md) · [V1 拓印图形](./skills/photo-rubbing-poster/references/prompt.md) · [V2 照片提炼成符号](./skills/photo-rubbing-poster/references/photo-to-symbol-prompt.md) |
| 07 | 地景海报 | 人物、动物或自然照片；也可用插画 | 上半保留原图，下半以辫状河流和三角洲重构主体 | [让河流长成万物形](./skills/river-delta-poster.md) |

完整专题页：[把记忆做成作品](./collections/memory-into-art/README.md)

## 我们怎样收录 Skill

这里不追求囤积最多的工具。每个 Skill 都要回答：

- **输入什么**：需要准备哪类照片或素材；
- **获得什么**：最终会形成哪种创作结果；
- **适合什么**：它更适合记录哪类时刻；
- **证据在哪里**：原始项目、案例和核验日期是什么；
- **验证到哪一步**：已收录、已实测，还是已有不同成员复现。

## 验证状态

| 状态 | 含义 |
|---|---|
| 已收录 | 已确认来源、创作形式和公开案例存在 |
| 已实测 | 已使用自己的照片完成一次输入—输出 |
| 社群验证 | 已有不同成员使用自己的素材完成并反馈 |

**v0.1** 收录的 5 个外部项目已完成来源核验。新增的照片拓印海报是本仓库整理的提示词方法，附真实照片的手工拼版案例，尚未用图像生成模型实测。地景海报已归档可复制提示词，待实测。

## 来源与授权边界

- 外部 Skill 保留原始项目链接与核验日期；本仓库整理的方法标明来源及实际验证进度。
- 本仓库不重新分发授权不明确的源码、完整提示词或原始照片。
- 使用和改编任何外部项目时，以其当前 License 与作者说明为准。
- 对于无法确认的信息，会明确写出“未公开”或“待实测”，不把推断包装成事实。

## 一起完成下一版

Photo2Memory 由 **Sylan AI 实践社**发起。GitHub 负责公开 Skill、来源和验证状态；共创则从成员自己的照片出发，沉淀真实输入、输出、踩坑和判断。

如果你也想贡献一份实践，请阅读 [参与共建](./CONTRIBUTING.md)，并使用 [Skill 卡模板](./templates/skill-card.md)。社区共创可以使用 [任务模板](./templates/community-task.md)。

版本计划见 [Roadmap](./ROADMAP.md)。
