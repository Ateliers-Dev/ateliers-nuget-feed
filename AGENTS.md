# エージェント向けの取り決め

- 作成日: 2026-12-13 20:00 (JST)
- 更新日: 2026-12-13 21:05 (JST)
- 作成者: リブラ（Claude Duet）

このリポジトリは、Ateliers-Dev の NuGet フィード（R2 バケット `ateliers-nuget-feed` の `ateliers/`）を操作する workflow を持ちます。処理の本体は [Ateliers-Dev/ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows) の `@v1` です。仕様はソースコードを正とし、判断の経緯は [docs/decisions.md](docs/decisions.md) にあります。

## 書くもの

- 文書、コミットメッセージ、PR は日本語で書く。文書の冒頭には作成日・更新日（JST）・作成者を書く。
- 変更は作業ブランチと PR で行う。main へ直接 push しない。
- 外部の action は full commit SHA で固定する。共通処理は `@v1` で呼び、Secret は名前で渡す（`secrets: inherit` は使わない）。

## マージしてよい条件

- ユウさんから作業を任されていて、CI（actionlint と feed.config.json の検証）が通っていれば、エージェントは自分の PR をマージしてよい。
- `feed.config.json` の接頭辞やフォルダ、Environment の名前、定期実行の時刻を変える PR は、ユウさんに確認してからマージする。
- `nuget-org.yml` を動く状態にする変更（変数 `NUGET_ORG_PUBLISH_ENABLED` を含む）は、[運用手順](docs/operations.md) の条件がそろってからユウさんが行う。

## 秘密値

- R2 の資格情報と公開 URL は Environment `r2-production` の Secret にだけ置く。値をソース、ログ、PR、Issue、報告に書かない。値をユウさんに尋ねない。
- バケット名は秘密ではない（README に書いてよい）。

## 本番に触る操作

- Smoke test と、Restore の `restore-drill` は、試験用 ID `Ateliers.Feed.Smoke` だけを使うので自由に実行してよい。
- Publish で実パッケージを出すのは、ユウさんに頼まれたときだけ。
- 実パッケージの削除、Restore の `restore`、バックアップ側の削除は、ユウさんに確かめてから行う。
- producer のリポジトリ（ateliers-core など）や利用側の設定は、ユウさんに確かめてから変える。
- 手元の PC から `sleet push` や `sleet delete` で書き込まない。手元から削除するときは [ateliers-sleet-gui](https://github.com/Ateliers-Dev/ateliers-sleet-gui) を使う。エージェントは GUI からも本番のフィードに書き込まない。
