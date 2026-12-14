# 運用手順

- 作成日: 2026-12-13 15:15 (JST)
- 更新日: 2026-12-15 02:05 (JST)
- 作成者: リブラ（Claude Duet）

Ateliers-Dev（このリポジトリ、`ateliers/`）と Atelier Yuu（Yuu503/atelier-yuu-nuget-feed、`atelier-yuu/`）で手順は同じです。以下はこのリポジトリの例で、Atelier Yuu 側ではフォルダ名を `atelier-yuu` に読み替えます。
どの操作も、リポジトリの Actions タブで workflow を選び、Run workflow（ブランチは main）から実行します。

## 公開する

1. **Publish** を実行する。
   - source-repository: 取り出すリポジトリ（公開リポジトリだけ。例 `Ateliers-Dev/ateliers-core`）
   - source-ref: ブランチかタグ（例 `main`）
   - project: pack する csproj のパス
   - version: 空なら csproj の版のプレリリース部分を外し、`-preview.<実行番号>` を付ける
2. 実行結果の Summary に、公開した ID とバージョンが出る。匿名 restore の確認まで済んでいる。

止まる場合:

- ID が `Ateliers.` で始まらない、または Atelier Yuu 側に同じ ID がある
- 同じ ID とバージョンがもうある（上書きはしない。新しいバージョンで出す）

### producer のタグで公開する

Ateliers-Dev/ateliers-core では、`v<版>`（例 `v0.3.0-alpha.1`）のタグを push すると、その CI/CD Pipeline がテストと pack の確認のあとで、共通処理の reusable workflow を直接呼んでこのフィードに公開します（source-ref はそのタグ、version はタグの版）。このリポジトリの Publish は動きません。

- 結果は ateliers-core の Actions の実行（job `publish-feed`）の Summary で確かめる。このリポジトリの Actions には出ない。
- タグの版と csproj の `Version` が違う、タグのコミットが main にない、といった場合は公開の前に止まる。
- R2 の資格情報は Ateliers-Dev の Organization secrets `NUGET_FEED_R2_*` から渡る。フィードのバケットだけに書ける producer 用のトークンで、このリポジトリの Environment `r2-production` のトークンとは別。判断の経緯は [決定記録](decisions.md) の「producer からの公開」。
- producer はこのリポジトリの `feed.config.json` の写し（ateliers-core では `.github/nuget-feed.config.json`）を持つ。フォルダや接頭辞を変えるときは両方を直す。

## nuget.org への正式版

nuget.org への公開は、このリポジトリではなく producer 側で行います。ateliers-core では、そのリポジトリの **Publish to nuget.org**（`ci-cd-nuget.org.yml`、手動実行のみ）を使います。手順と API キーの置き場所は ateliers-core の README「パッケージの公開」にあります。

## 削除する

1. **Delete** を実行し、package-id、package-version、confirm（`ID@バージョン`）を入れる。
2. 削除後に取得できないことまで確かめて終わる。

削除しても、その版を使っている利用側は restore できなくなります。実パッケージを消す前に、使っているところがないか確かめてください。

### GUI で一覧を見る・削除する

Windows では [ateliers-sleet-gui](https://github.com/Ateliers-Dev/ateliers-sleet-gui) でも、フィードの一覧を見て1つの版を削除できます。

1. R2 の資格情報を画面で入れる。「環境変数に保存」を押すと、`ATELIERS_R2_ACCOUNT_ID` などの `ATELIERS_` で始まるユーザー環境変数に保存され、次の起動から読み込まれる（名前の一覧は GUI の README）。押さなければ保存されない。
2. フォルダ（`ateliers` か `atelier-yuu`）を選んで「一覧を読む」。
3. 版を選んで「選んだ版を削除」を押し、確認欄に `ID@バージョン` を入れる。削除後に取得できないことを GUI が確かめる。

GUI も Sleet の `.feedlock` を取ってから書き込むので、Actions のジョブとは同時に書き込みません。GUI での削除は Actions の実行記録に残らないので、実パッケージを消したときは、どこかにメモを残してください。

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

手元の `sleet` コマンドでは書き込み（push や delete）をしないでください。手元から削除するときは ateliers-sleet-gui を使います。どちらも Sleet のロックは取りますが、`sleet` コマンドは設定を間違えやすく、ID の接頭辞や他フィードとの重複も確かめません。

## 資格情報を更新する

R2 の API トークンは2つあります。作り直すとき（漏れた疑いがあるときも同じ）は、該当するほうを入れ替えます。

フィード用（このリポジトリと Yuu503/atelier-yuu-nuget-feed の Environment `r2-production`）:

1. Cloudflare の R2 で、新しいトークンを Object Read & Write、対象は `ateliers-nuget-feed` と `ateliers-nuget-feed-backup` の2つで作る。
2. 両方のリポジトリの Environment `r2-production` で、`R2_ACCESS_KEY_ID` と `R2_SECRET_ACCESS_KEY` を新しい値に更新する。
3. 両方のリポジトリで **Smoke test** を実行し、通ることを確かめる。
4. Cloudflare で古いトークンを削除する。

producer 用（Ateliers-Dev の Organization secrets）:

1. Cloudflare の R2 で、新しいトークンを Object Read & Write、対象は `ateliers-nuget-feed` だけで作る。
2. Ateliers-Dev の Settings → Secrets and variables → Actions で、Organization secrets の `NUGET_FEED_R2_ACCESS_KEY_ID` と `NUGET_FEED_R2_SECRET_ACCESS_KEY` を新しい値に更新する（Repository access は変えない）。
3. Cloudflare で古いトークンを削除する。次の producer のタグの公開で動くことを確かめる。

## うまくいかないときの切り分け

| 見えたこと | 原因として多いもの | 対処 |
| --- | --- | --- |
| 「Environment r2-production の Secret が足りません」 | Environment の Secret が欠けている、または呼び出し側の workflow で Secret を名前で渡していない。producer からの公開では、Organization secrets `NUGET_FEED_R2_*` の Repository access にその producer が入っていない | Environment の Secret 4件を確かめる。workflow の `secrets:` に4つとも書かれているか確かめる。producer なら Organization secrets 4件の Repository access を確かめる |
| 「R2_PUBLIC_BASE_URI は https:// で始まり / で終わる URL にしてください」 | 公開 URL の末尾の `/` が抜けている、またはフォルダ名まで入れている | r2.dev の URL を末尾 `/` 付き、フォルダなしで入れ直す |
| 「このフィードに載せられない ID です」「ほかのフィード（…）にすでにあります」 | 接頭辞の取り決めに合わない ID、または Atelier Yuu 側に同じ ID がある | [接頭辞ルール](package-id-prefix-rules.md) を確かめる。同じ ID は両方に置かない |
| 「すでに公開済みです」 | 同じ ID とバージョンが公開済み | 上書きはしないので、新しいバージョンで出す |
| pack で NU5026（dll が見つからない） | 共通処理が古い版を指している | 共通処理は build してから pack する。呼び出し側が `@v1` を参照しているか確かめる |
| ジョブが Sleet のロック待ちで進まない | もう一方のフィードの書き込み中、または強制終了でロックが残った | 両方のリポジトリの Actions を見て、動いているものがなければ「ロックが残ったとき」の手順で解除する |
| 「フィードの index.json を確かめられません（HTTP …）」や「匿名で restore できませんでした」 | 公開 URL の誤り、r2.dev の公開アクセスが無効、Cloudflare 側の障害 | Cloudflare で r2.dev の公開が有効か確かめ、`R2_PUBLIC_BASE_URI` を見直してから Smoke test を実行する。未初期化のフィード（404）は Smoke test が初期化する |
| 匿名 restore が 429 で失敗する | r2.dev のレート制限 | 少し待って再実行する。続くなら独自ドメインの検討を [決定記録](decisions.md) に戻す |
| 「削除したはずの … を restore できてしまいました」 | 削除自体の失敗、または配信側に古い内容が残っている | ログで delete の結果を見る。削除できていれば数分おいて Smoke test を再実行する |
| Sleet の validate が失敗する | 途中で止まった書き込みで、index と実体がずれた | ログで欠けているファイルを確かめる。戻す必要があれば、Restore の `restore-drill` で手順が通ることを確かめてから `restore` で直前のバックアップに戻す |

どれにも当たらないときは、失敗した実行のログの `::error::` の行と、Summary の内容から追います。

## Atelier Yuu の間借りの取り決め

Atelier Yuu のフィード（Yuu503/atelier-yuu-nuget-feed）は、Ateliers-Dev のバケット `ateliers-nuget-feed` の `atelier-yuu/` フォルダを間借りしています。

- **置き場所:** Atelier Yuu が書き込むのは `atelier-yuu/` だけ。Ateliers-Dev は `ateliers/` だけ。バックアップも同じフォルダ名で分ける。
- **パッケージ ID:** Atelier Yuu は `AtelierYuu.` と `Ateliers.` で始まる ID を置ける。Ateliers-Dev は `Ateliers.` だけ。同じ ID は両方に置かない（workflow が他方のフィードを見て拒否する）。
- **依存の向き:** `Ateliers.` のパッケージは `AtelierYuu.` のパッケージに依存しない。依存は Atelier Yuu から Ateliers-Dev への一方向だけ。
- **共通処理:** 両方とも ateliers-nuget-feed-workflows の `@v1` を使う。Atelier Yuu 側だけ別の版に固定することもできる。
- **資格情報:** フィード用の R2 トークンは1つを両方の Environment `r2-production` に置いている。更新するときは両方とも入れ替え、両方で Smoke test を通す。Ateliers-Dev の producer 用トークン（Organization secrets）はバケット単位なので `atelier-yuu/` にも書けるが、producer は自分の `feed.config.json` の写しのフォルダにだけ公開する。
- **実行の重なり:** 同じリポジトリの中は concurrency で1本ずつ、リポジトリの間（2つのフィードと producer）は Sleet のロックで1本ずつになる。定期バックアップは30分ずらしている（Ateliers-Dev 03:00、Atelier Yuu 03:30）。
- **復元:** 復元はそれぞれ自分のフォルダだけを戻す。もう一方のフィードには影響しない。
- **費用:** R2 の料金は Ateliers-Dev のバケットとしてまとめて扱う。無料枠（保存 10 GB/月など）を超えそうになったら、フォルダごとの使用量を見て相談する。
- **独立するとき:** Atelier Yuu が自分のバケットを持つ場合は、`atelier-yuu/` をコピーし、公開 URL が変わることを利用側へ知らせる。それまで古いフォルダは消さない。
