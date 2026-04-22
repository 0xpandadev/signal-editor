# Signal Editor

Signal Editor 是一个把粗糙素材打磨成可发布内容的 AI Skill。

它不是普通的写作助手，而是一个内容收尾编辑器。你可以输入草稿、灵感、文章提纲、播客摘要、资料要点或零散笔记，它会提取其中真正有价值的信号，并改写成适合博客、X、Instagram、官方发布、newsletter 或播客脚本的成稿。

## 它能做什么

- 从混乱素材中提取核心观点
- 生成标题、开头 hook、导语、正文结构和完整成稿
- 改写成博客、社交媒体、官方口吻或播客口吻
- 在不捏造事实的前提下优化表达、节奏、情绪和传播性
- 让内容更清晰、更有吸引力，也更适合具体平台

## 内置编辑框架

- StoryBrand
- Golden Circle
- STEPPS
- Information Gap Theory
- PASONA / PASBECONA
- Hero's Journey
- Hooked
- Prospect Theory
- Weak Propagation
- Archetypes
- Pain / Pleasure / Itch
- Qiong Yao-style emotional storytelling

它不会把所有框架强行堆在一起，而是根据内容目标选择最有用的 1 到 3 个框架。

## 使用示例

```text
$signal-editor
把下面的草稿改成一篇更有吸引力的博客文章。请给出标题、开头、结构和完整正文。
```

```text
$signal-editor
把这个想法分别改写成 X 帖子、Instagram 文案和官方发布口吻。不要增加未经提供的事实。
```

```text
$signal-editor
把这个播客大纲改成自然、简洁、适合口播的脚本。
```

## 安装

如果你的 agent runtime 支持 GitHub skill installation:

```bash
npx skills add https://github.com/0xpandadev/signal-editor --skill signal-editor
```

也可以直接把 `skills/signal-editor` 复制到本地 skills 目录。
