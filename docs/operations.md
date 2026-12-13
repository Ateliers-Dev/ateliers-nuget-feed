# 運用手順

- 作成日: 2026-12-13 15:15 (JST)
- 更新日: 2026-12-13 15:15 (JST)
- 作成者: リブラ（Claude Duet）

Ateliers-Dev（このリポジトリ、`ateliers/`）と Atelier Yuu（Yuu503/atelier-yuu-nuget-feed、`atelier-yuu/`）で手順は同じです。以下はこのリポジトリの例で、Atelier Yuu 側ではフォルダ名を `atelier-yuu` に読み替えます。
どの操作も、リポジトリの Actions タブで workflow を選び、Run workflow（ブランチは main）から実行します。

## 公開する

1. **Publish** を実行する。
   - source-repository: 取り出すリポジトリ（公開リポジトリだけ。例 `Ateliers-Dev/ateliers-core`）
   - source-ref: ブランチかタグ（例 `master`）
   - project: pack する csproj のパス
   - version: 空なら csproj の版のプレリリース部分を外し、`-preview.<実行番号>` を付ける
2. 実行結果の Summary に、公開した ID とバージョンが出る。匿名 restore の確認まで済んでいる。

止まる場合:

- ID が `Ateliers.` で始まらない、または Atelier Yuu 側に同じ ID がある
- 同じ ID とバージョンがもうある（上書きはしない。新しいバージョンで出す）

## 削除する

1. **Delete** を実行し、package-id、package-version、confirm（`ID@バージョン`）を入れる。
2. 削除後に取得できないことまで確かめて終わる。

削除しても、その版を使っている利用側は restore できなくなります。実パッケージを消す前に、使っているところがないか確かめてください。

## 動作を確かめる

- **Smoke test**: 試験用パッケージ `Ateliers.Feed.Smoke` で、公開・匿名 restore・再公開の拒否・削除・削除後の確認を通す。資格情報を更新したあとや、template を変えたあとに使う。
- **Restore**（operation: `restore-drill`）: 試験用パッケージだけで、バックアップから戻せることを一通り確かめる。

## バックアップと復元

- **Backup** は毎週月曜 03:00 (JST)（Atelier Yuu 側は 03:30）に動き、手動でも実行できる。`ateliers-nuget-feed-backup` の同じフォルダ名の下へコピーする。フィードから消えたファイルもバックアップ側には残る。
- 復元は **Restore** を operation: `restore`、confirm: `restore ateliers` で実行する。バックアップの中身をフィードのフォルダへすべて上書きコピーし、フィードを検証する。最後のバックアップより後に公開した版は一覧から消えるので、必要なら Publish で出し直す。

## ロックが残ったとき

Sleet はバケット直下の `.feedlock` でロックを取り、2つのフィードが共有します。ロックに期限はないため、ジョブが途中で強制終了すると、両方のフィードの書き込みが「ロック待ち」で止まり続けます。

1. Actions で、どちらのリポジトリにも動いている workflow がないことを確かめる。
2. 手元の PC で Sleet 8.0.0 を入れ、R2 の資格情報を環境変数に入れて次を実行する（値はシェルの中だけで使い、ファイルやログに残さない）。

```bash
dotnet tool install --global sleet --version 8.0.0
export SLEET_FEED_TYPE=s3 SLEET_FEED_PROVIDER=r2
export SLEET_FEED_BUCKETNAME=ateliers-nuget-feed
export SLEET_FEED_SERVICEURL="https://<アカウント ID>.r2.cloudflarestorage.com"
export SLEET_FEED_BASEURI="<公開 URL>ateliers/" SLEET_FEED_PATH="<公開 URL>ateliers/" SLEET_FEED_FEEDSUBPATH=ateliers
export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=...
sleet unlock --config none
```

手元から書き込み（push や delete）はしないでください。直列化は Actions の concurrency で保っているので、手元からの書き込みはその外になります。

## 資格情報を更新する

R2 の API トークンを作り直すとき（漏れた疑いがあるときも同じ）:

1. Cloudflare の R2 で、新しいトークンを Object Read & Write、対象は `ateliers-nuget-feed` と `ateliers-nuget-feed-backup` の2つで作る。
2. 両方のリポジトリの Environment `r2-production` で、`R2_ACCESS_KEY_ID` と `R2_SECRET_ACCESS_KEY` を新しい値に更新する。
3. 両方のリポジトリで **Smoke test** を実行し、通ることを確かめる。
4. Cloudflare で古いトークンを削除する。

## nuget.org への正式版

**Publish to nuget.org** は置いてあるだけで動きません。使い始めるときは、リポジトリ変数 `NUGET_ORG_PUBLISH_ENABLED` を `true` にし、Environment `nuget-org` と Secret `NUGET_API_KEY` を用意します。
