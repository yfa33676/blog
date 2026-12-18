# blog

Hugo + Cloudflare Workers（https://blog.e-do-kiriko.workers.dev）。

## 記事の書き方

`content/posts/` に Markdown ファイルを作って push すると公開される。

```markdown
---
title: "記事タイトル"
date: 2026-12-18
---

本文。
```

- ファイル名がそのまま URL になる（例: `first.md` → `/posts/first/`）
- 下書きは front matter に `draft: true` を付ける
- ローカル確認は `hugo server`
