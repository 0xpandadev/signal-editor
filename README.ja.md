# Signal Editor

Signal Editor は、粗いネタや下書きを、公開できるレベルのコンテンツに仕上げるためのスキルです。

単に文章を書くスキルではありません。メモ、概要、記事案、下書き、文字起こし、資料の要点から「本当に伝えるべきシグナル」を見つけ、ブログ、X、Instagram、公式発信、ニュースレター、ポッドキャスト向けに整えます。

## できること

- 粗い素材から、読者に刺さる主張を抽出する
- タイトル案、冒頭フック、リード文、本文構成を作る
- ブログ、X、Instagram、公式文、ポッドキャスト台本に変換する
- 事実を勝手に増やさず、表現、順番、トーン、リズムを整える
- バズりやすさ、読みやすさ、信頼感、感情の強さを調整する

## 内蔵している編集レンズ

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
- Qiong Yao 的な情緒表現

これらを全部盛りするのではなく、コンテンツの目的に応じて 1〜3 個だけ選んで使います。

## 使い方例

```text
$signal-editor
以下の下書きを、ブログ記事として仕上げて。タイトル案を5つ、リード文、本文構成、完成稿まで出して。
```

```text
$signal-editor
このネタを、X投稿、Instagramキャプション、公式発信用の3パターンに変換して。
事実は増やさず、表現だけ強くして。
```

```text
$signal-editor
このポッドキャスト概要を、自然に話せる台本にして。短く、わかりやすく、温度感を少し出して。
```

## インストール

GitHub skill installation に対応している環境なら:

```bash
npx skills add https://github.com/0xpandadev/signal-editor --skill signal-editor
```

または `skills/signal-editor` をローカルの skills ディレクトリに配置してください。
