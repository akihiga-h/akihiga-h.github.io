# akihiga-h.github.io

akihiga-h（個人開発者）が配信しているアプリのサポートページとプライバシーポリシーです。
GitHub Pages で https://akihiga-h.github.io/ として公開しています。

## 構成

```
.
├── index.html                 # トップ（アプリ一覧・お問い合わせ・運営者）
├── assets/
│   ├── style.css              # 共通スタイル（アプリと同じ和モダンの配色）
│   ├── tenpuzzle-icon.png     # テンパズルのアイコン（256px）
│   ├── sapuriban-icon.png     # サプリ番のアイコン（256px）
│   └── osanpotozan-icon.png   # おさんぽ登山のアイコン（256px）
├── tenpuzzle/
│   ├── index.html             # テンパズルのサポート（遊び方・よくある質問・お問い合わせ）
│   └── privacy/index.html     # テンパズルのプライバシーポリシー
├── sapuriban/
│   ├── index.html             # サプリ番のサポート（使い方・よくある質問・お問い合わせ）
│   └── privacy/index.html     # サプリ番のプライバシーポリシー
└── osanpotozan/
    ├── index.html             # おさんぽ登山のサポート（使い方・よくある質問・お問い合わせ）
    └── privacy/index.html     # おさんぽ登山のプライバシーポリシー
```

トップとテンパズルのページは日本語と英語の併記です（英語はページ下部の `#en`）。
サプリ番とおさんぽ登山はアプリが日本語だけなので、ページも日本語だけです。

## アプリを追加するとき

1. `<アプリ名>/index.html`（サポート）と `<アプリ名>/privacy/index.html`（プライバシーポリシー）を作る
2. トップの `index.html` のアプリ一覧に追加する
3. お問い合わせフォーム（Google フォーム）の「アプリ / App」の選択肢に追加し、
   そのアプリを選んだ状態で開くリンク（`?usp=pp_url&entry.630423874=<選択肢の文字列>`）をサポートページに載せる

プライバシーポリシーは、アプリごとに扱う情報が違うため、アプリごとに書く。

## 手元で確認する

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

ブラウザで http://127.0.0.1:8765/ を開く。
