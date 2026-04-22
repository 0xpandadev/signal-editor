# Signal Editor

Signal Editor turns rough material into publishable content.

It is built for the last mile of content work: taking notes, drafts, article ideas, transcripts, summaries, or source material and turning them into sharper titles, stronger hooks, cleaner structure, better tone, and platform-ready variants.

## What It Does

- Finds the real signal inside messy input
- Rewrites drafts for blogs, X, Instagram, newsletters, official posts, and podcasts
- Creates title options, hooks, leads, short-form variants, and final polished copy
- Preserves the user's facts while improving narrative, rhythm, and emotional force
- Uses proven content frameworks as editing lenses, not as buzzwords

## Built-In Editorial Lenses

Signal Editor includes grounded references for:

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

The skill chooses only the frameworks that actually help the content. It is designed to avoid generic AI writing, empty hype, unsupported claims, and fake citations.

## Example Prompts

```text
$signal-editor
Here is a rough draft. Rewrite it into a polished blog post with a stronger hook, clearer structure, and 5 title options.
```

```text
$signal-editor
Turn this idea into one X post, one Instagram caption, and one official company announcement. Keep the facts unchanged.
```

```text
$signal-editor
Polish this podcast outline into a natural spoken script. Make it concise, warm, and easy to follow.
```

## Repository Structure

```text
skills/signal-editor/
  SKILL.md
  agents/openai.yaml
  references/
    editorial-quality-gate.md
    output-patterns.md
    source-grounding.md
    theory-grounding-pack.md
```

## Installation

If your agent runtime supports GitHub skill installation:

```bash
npx skills add https://github.com/0xpandadev/signal-editor --skill signal-editor
```

Or copy `skills/signal-editor` into your local skills directory.

## Other Languages

- [日本語 README](README.ja.md)
- [中文 README](README.zh.md)
