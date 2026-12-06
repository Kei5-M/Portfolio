# 学習記録ブログ用 Hugo テーマ「manabi」シンプル版

加瀬亮オフィシャルサイト（ryokaseoffice.com）の作り方を参考にした、文字だけで組む最小構成のテーマです。

## 参考サイトから取り入れたこと

| 参考サイトの特徴 | このテーマでの扱い |
| --- | --- |
| 生成り色（#e8e8de 前後）の背景が下に向かって白くなる | `html` の背景に同じ色のグラデーションを固定 |
| 文字は濃い紫がかった墨色（#312a47）、明朝体、11〜13px と小さめ | 同じ色・明朝体。読み物なので本文だけ 14.5px に上げた |
| 欧文は Garamond、名前は字間を大きく空ける | 欧文と数字は Garamond 系、サイト名は字間 0.7em |
| 左上から余白 50px、中央寄せしない一段組み | 左寄せ・最大幅 640px |
| トップは名前と縦並びのメニューだけ。お問い合わせは少し離す | 同じ構成。ご要望の「最近の更新 10 件」をその下に追加 |
| 下層ページにはグローバルナビがなく、ページ名だけ | 左上に小さな道しるべ（サイト名 / 一覧名）だけ |
| 出演作は「年・作品名・監督」の表。年はその年の最初の行だけ | 記事一覧を「年・タイトル・カテゴリ」の表に |
| 映画／TV／その他／CM の切り替え。今いる項目は灰色＋下線 | 学習記録はカテゴリ、番外編は旅行記／読書記録の切り替え |
| 経歴は本文と「2026.2.18更新」の日付だけ | 経歴の表＋ブログの目的＋最終更新日 |
| 画像・枠線・アイコン・装飾なし | 同じ。広告だけは例外として記事末尾に小さく配置 |

言語切り替え（参考サイトの ENGLISH）はご要望どおり入れていません。

## 動作要件

- Hugo **v0.158.0 以上**（extended 版は不要）

```bash
cd studylog
hugo server     # 開発サーバー（広告位置は点線の枠で表示）
hugo            # 本番ビルド → public/
```

## ページ構成

| URL | 内容 | テンプレート |
| --- | --- | --- |
| `/` | サイト名・メニュー・最近の更新 10 件 | `home.html` |
| `/posts/` | 学習記録の全件（年ごと） | `section.html` |
| `/categories/<名前>/` | カテゴリ別の一覧 | `term.html` |
| `/extra/`、`/extra/travel/`、`/extra/books/` | 番外編 | `section.html` |
| `/posts/<記事>/` など | 記事 | `page.html` |
| `/about.html` | 経歴とブログの目的 | `about.html` |
| `/privacy.html` | プライバシーポリシー | `simple.html` |

## 記事の書き方

```bash
hugo new content posts/my-article.md                        # 学習記事
hugo new content --kind books  extra/books/book-title.md    # 読書記録
hugo new content --kind travel extra/travel/trip-name.md    # 旅行記
```

```yaml
title: Linux のパーミッションを整理する
date: 2026-11-10
lastmod: 2026-12-01     # 更新したら書き換える → トップの並び順に反映
categories: [Linux]
# toc: true             # 長い記事だけ目次を出す
```

一覧の右列には、学習記事ならカテゴリ、読書記録なら著者、旅行記なら行き先が出ます。

## 収益化

- `hugo.toml` の `[params.adsense] client` に `ca-pub-…` を入れると、本番ビルドで AdSense のスクリプトと `ads.txt` が出力されます。
- 広告ユニットを置くのは **記事の末尾**（`article_bottom`）と、本文中に `{{< ad >}}` を書いた位置だけです。トップや一覧には出しません。
- AdSense の「自動広告」を管理画面でオンにすると、ページのあちこちに広告が自動で入り、このデザインの静けさが崩れます。広告ユニットだけを使うのがおすすめです。
- アフィリエイトリンクは `{{< affiliate url="…" title="商品名" >}}`。使った記事には広告表記が自動で付きます（ステマ規制への対応）。読書記録で `book.affiliate_url` を書いた場合も同じです。
- 広告を出さないページは front matter に `ads: false`（経歴とプライバシーポリシーは設定済み）。
- 広告タグは一般的な AdSense の形式で書いています。管理画面のコードと違う場合は `layouts/_partials/ads/` を合わせてください。`privacy.md` の文面もひな形です。

## 調整しやすい箇所

- 色・文字サイズ・余白: `themes/manabi/assets/css/main.css` 冒頭の変数と各ブロック
- サイト名の下の欧文: `params.subtitle`
- トップの件数・対象: `params.recent_count`、`params.home_sections`
