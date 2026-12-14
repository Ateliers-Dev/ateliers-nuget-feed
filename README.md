# ateliers-nuget-feed

- 作成日: 2026-12-13 14:23 (JST)
- 更新日: 2026-12-15 16:30 (JST)
- 作成者: リブラ（Claude Duet）

Ateliers-Dev の NuGet パッケージ（`Ateliers.` で始まる ID）を、Cloudflare R2 上の Sleet フィードで配布するためのリポジトリです。
フィードは匿名で読めますが、URL は積極的には公開していません。使う人には個別に伝えます。

## 構成

- フィードの実体: R2 バケット `ateliers-nuget-feed` の `ateliers/` フォルダ
- バックアップ: `ateliers-nuget-feed-backup` の `ateliers/` フォルダ（毎週と手動）
- 判断の経緯: [docs/decisions.md](docs/decisions.md)、エージェント向けの取り決め: [AGENTS.md](AGENTS.md)
- 処理の本体: [Ateliers-Dev/ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows) の reusable workflow（`@v1` を参照）
- 設定: `feed.config.json`（秘密ではない値だけ）
- 資格情報: Environment `r2-production` の Secret 4つ（main ブランチからだけ使える）。producer（ateliers-core）は、フィードのバケットだけに書ける別のトークンを Ateliers-Dev の Organization secrets から使う

同じバケットの `atelier-yuu/` フォルダには [Yuu503/atelier-yuu-nuget-feed](https://github.com/Yuu503/atelier-yuu-nuget-feed) のフィードがあります。同じ ID を両方に載せることはできません。

## workflow

| workflow | すること |
| --- | --- |
| Smoke test | 試験用パッケージ `Ateliers.Feed.Smoke` で公開・匿名 restore・再公開の拒否・削除・削除後の確認を通す |
| Publish | 公開リポジトリのブランチかタグを pack して公開する（手動実行）。版を空にすると csproj の版に `-preview.<実行番号>` を付ける |
| Delete | 1つの ID とバージョンを削除する。確認欄に `ID@バージョン` が必要 |
| Backup | バックアップ用バケットへコピーする（毎週月曜 03:00 JST と手動） |
| Restore | `restore-drill` で復元の訓練、`restore` でバックアップから戻す（確認欄に `restore ateliers`） |

どの workflow も同じ concurrency グループで直列に動きます。

ateliers-core の `v<版>` のタグは、ateliers-core の CI/CD Pipeline が共通処理を直接呼んで、このフィードに公開します（このリポジトリの workflow は動きません）。ほかのリポジトリとの間は Sleet のロックで直列になります。nuget.org への公開も producer 側（ateliers-core の Publish to nuget.org）で行います。経緯は [決定記録](docs/decisions.md) の「producer からの公開」。

Actions を使わずに一覧を見たり1つの版を削除したりするときは、Windows 用の [ateliers-sleet-gui](https://github.com/Ateliers-Dev/ateliers-sleet-gui) も使えます。

## 文書

- [パッケージ ID の接頭辞ルール](docs/package-id-prefix-rules.md)
- [利用側の nuget.config](docs/consumer-nuget-config.md)
- [運用手順](docs/operations.md)
