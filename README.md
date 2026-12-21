My website: https://stpolisci.github.io/

## Notes の投稿手順

1. リポジトリ直下でテンプレートを複製する。記事ごとに固有の英数字とハイフンでディレクトリ名を指定する。

   ```sh
   cp -R notes/_template notes/posts/my-first-note
   ```

2. `notes/posts/my-first-note/index.qmd` のタイトル、公開日（YYYY-MM-DD）、概要、カテゴリ、本文を編集する。画像は記事と同一のディレクトリに配置し、`![](figure.png)` で参照する。
3. `quarto preview` で表示を確認する。`draft: true` の記事は通常のビルドで一覧・検索・サイトマップから除外され、本文のないHTMLが生成される。公開時は `draft: false` に変更する。未来の日付に予約投稿の機能はない。
4. `quarto render` でサイト全体を生成し、`docs/notes/notes.html` と個別記事を確認する。記事は公開日の降順で自動掲載される。
5. 記事ディレクトリと `docs/` の変更をコミットし、GitHub にプッシュする。公開リポジトリでは下書きのソースも閲覧可能である。
