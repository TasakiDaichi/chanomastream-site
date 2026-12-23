# chanomastream-site

iPhone専用ゲーム「茶の間ストリーム」の公開ページ（サポート・プライバシーポリシー）です。GitHub Pages で公開しています。

| ページ | URL | 元のファイル |
|---|---|---|
| サポート（トップ） | https://tasakidaichi.github.io/chanomastream-site/ | `index.md` |
| プライバシーポリシー | https://tasakidaichi.github.io/chanomastream-site/privacy.html | `privacy.md` |
| サポート（英語） | https://tasakidaichi.github.io/chanomastream-site/en/ | `en/index.md` |
| プライバシーポリシー（英語） | https://tasakidaichi.github.io/chanomastream-site/en/privacy.html | `en/privacy.md` |

## 直し方

- 文章は `.md` ファイル（Markdown）を書き換えて main に push すると、数分で公開ページに反映されます。
- 見た目（色・余白・ヘッダー）は `_layouts/default.html`、運営者名とメールアドレス（ページの下に出るもの）は `_config.yml` にあります。`privacy.md` の本文にも運営者名とメールアドレスがあるので、変えるときは両方直してください。
- App Store Connect に上の URL を登録するので、`privacy.md` のファイル名は変えないでください。
- ポリシーを変えたときは、ページの最後の「制定日」の下に改定日を書き足してください。
- アプリに通信、広告、課金、ランキングなどを足すときは、公開する前に `privacy.md` を見直してください。
- 日本語のページを変えたときは、`en/` の英語のページも同じ内容に直してください。

## ファイル

```
chanomastream-site/
├─ _config.yml           サイトの設定（名前・URL・運営者の情報）
├─ _layouts/default.html  すべてのページの見た目
├─ index.md              サポート（トップ）
├─ privacy.md            プライバシーポリシー
├─ en/                   英語のページ（index.md・privacy.md）
└─ assets/icon.png       ヘッダーのアイコン
```
