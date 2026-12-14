# 決定記録

- 作成日: 2026-12-13 20:00 (JST)
- 更新日: 2026-12-15 16:30 (JST)
- 作成者: リブラ（Claude Duet）

R2＋Sleet の NuGet フィードを、旧正式設計（legacy-template-nuget-feed、legacy-ateliers-nuget-feed、legacy-atelier-yuu-nuget-feed、ateliers-poc-sleet の docs）から作り直したときの判断をまとめます。

## 正とするもの

2026-12-13 のユウさんの判断で、新しい構成が旧正式設計を置き換えます。仕様はこの3つのリポジトリのソースコードを正とします。

- [Ateliers-Dev/ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows): 共通処理
- Ateliers-Dev/ateliers-nuget-feed（このリポジトリ）: Ateliers-Dev のフィード
- [Yuu503/atelier-yuu-nuget-feed](https://github.com/Yuu503/atelier-yuu-nuget-feed): Atelier Yuu のフィード

旧設計の文書と実装は調査の証跡として残し、新しい構成の仕様としては使いません。

## 旧設計から変えた点

| 旧設計 | 新しい構成 | 理由 |
| --- | --- | --- |
| C# の実行器（約4,400行）が Sleet を子プロセスで呼ぶ | workflow から Sleet を直接呼び、足りない確認は bash の短いスクリプトで書く | PoC と同じ形で動くと分かっていて、作る量と壊れる場所が少ない |
| 制御用バケットの操作台帳と CAS saga で並行実行と途中失敗を管理 | owner ごとの Actions の concurrency で直列にし、2つのフィードの間は Sleet 8.0.0 のロックで直列にする。途中失敗は Sleet の検証と再実行で直す | 書き込み口が workflow だけなら、ロックの役目を Actions と Sleet が担える |
| producer が GitHub App で中央へ dispatch し、artifact を App で読む | 共通処理の Publish が、取り出すリポジトリとブランチかタグを指定して pack する。このリポジトリの Publish（手動実行）と、producer がタグの push で直接呼ぶ形がある（下の「producer からの公開」） | 配布経路を先に成立させ、App の作成と管理を省ける。pack は共通処理の中でするので artifact の受け渡しも要らない |
| 公開・削除の履歴を制御用バケットに保存 | Actions の実行記録と Summary を履歴とする | 追加のバケットと資格情報が要らない |
| owner ごとに別の配布基盤 | 1つのバケットの中で `ateliers/` と `atelier-yuu/` のフォルダに分ける | バケットと資格情報の管理を1組にできる（12/13 決定） |
| nuget.org と同じ ID を置かない | 同じ ID があってもよい。プレリリースは R2、正式版は nuget.org を想定 | どちらも自分で管理するフィードで、なりすましの心配が小さい（12/13 決定） |
| 独自ドメインで配る | r2.dev の公開 URL で配る | ateliers.dev の DNS はムームードメインで、独自ドメインには有料プランが要る（12/13 決定） |
| リリースは書き換えない固定タグだけ | 固定タグ（`v1.0.0` など）と Release を作り、呼び出し側が参照する `v1` は最新の v1.x へ付け直す | 呼び出し側を書き換えずに修正を届けつつ、各版は固定で残せる（12/13 決定） |

そのまま引き継いだ判断:

- 一度公開した ID とバージョンは上書きしない。直すときは新しいバージョンで出す。
- フィードは匿名で読める。書き込みの資格情報は owner のフィードリポジトリに置く。producer には、フィードのバケットだけに書ける別のトークンを Organization secrets で渡す（下の「producer からの公開」で変更）。
- 外部の action は full commit SHA で固定し、権限は最小にする。
- 公開 URL も含めて Secret に置き、ログではマスクされる状態を保つ。
- 削除後の確認は、対象の ID とバージョンの NU1101 か NU1102 だけを合格とする。

## producer からの公開

2026-12-15 のユウさんの判断で、ateliers-core でタグを push したら、ateliers-core から直接 R2 のフィードに公開する形にしました。

### 経緯

最初は、ateliers-core のタグの push から、このリポジトリの Publish を workflow_dispatch の API で起動する形にしました（ateliers-core PR #3、このリポジトリ PR #9）。起動には、このリポジトリだけを対象にした fine-grained PAT と、ateliers-core 側の Environment が要ります。PAT の作成と期限ごとの入れ替え、Environment の用意が producer ごとに要り、設定が重すぎるため、同じ日にやめました。

### 今の形

- ateliers-core の CI/CD Pipeline が、`v<版>` のタグの push でテストと pack の確認をしたあと、[ateliers-nuget-feed-workflows](https://github.com/Ateliers-Dev/ateliers-nuget-feed-workflows) の `sleet-feed.yml@v1` を operation `publish` で直接呼ぶ。source-ref はそのタグ、version はタグの版。
- 呼ぶ前に producer 側で、タグの版と csproj の `Version` が同じこと、タグのコミットが main に入っていることを確かめる。
- reusable workflow は呼び出し元の設定ファイルを読むので、producer にもこのリポジトリの `feed.config.json` と同じ内容の写しを置く（ateliers-core では `.github/nuget-feed.config.json`）。フォルダや接頭辞を変えるときは両方を直す。
- R2 の資格情報は Ateliers-Dev の Organization secrets（`NUGET_FEED_R2_ACCOUNT_ID`、`NUGET_FEED_R2_ACCESS_KEY_ID`、`NUGET_FEED_R2_SECRET_ACCESS_KEY`、`NUGET_FEED_R2_PUBLIC_BASE_URI`）に置き、Repository access を公開する producer（今は ateliers-core だけ）に絞る。producer は名前で渡す。producer 側に Environment や PAT は要らない。
- producer 用の R2 トークンは、このリポジトリの Environment `r2-production` のトークンとは別に作り、対象をバケット `ateliers-nuget-feed` だけにする（Object Read & Write）。バックアップ用バケット `ateliers-nuget-feed-backup` には書けない。
- このリポジトリの Publish（手動実行）は、タグを付けずに試すときや、ほかの公開リポジトリから出すときのために残す。
- 正式版のタグ（例 `v0.3.0`）も R2 に公開する。同じ ID と版が nuget.org にあってもよい（上の表）。nuget.org への公開は producer 側の手動の workflow（ateliers-core では `ci-cd-nuget.org.yml`）で行い、このリポジトリには置かない。

### 鍵の置き場所と範囲の理由

- **Organization secrets にする:** producer ごとに Environment や Secret を作らずに済む。producer を増やすときは、Secret の Repository access にそのリポジトリを足すだけでよい。
- **producer 用は別のトークンにする:** producer のリポジトリは、このリポジトリより変更の機会が多く、workflow を書き換えれば Secret を読み出せる。そこでトークンを分け、漏れたときに届く範囲をフィードのバケットに限る。バックアップ用バケットに書けなければ、フィードを壊されてもバックアップから戻せる。
- **Secret の名前を `NUGET_FEED_R2_*` にする:** このリポジトリの Environment `r2-production` の Secret（`R2_*`、両方のバケットに書けるトークン）と取り違えないため。

### 比べた方式

| 方式 | 採否 | 理由 |
| --- | --- | --- |
| producer から reusable workflow を直接呼び、Organization secrets の producer 用トークンを渡す | 採用 | producer 側の設定が Secret の Repository access だけで済む。トークンの範囲をフィードのバケットに絞れば、バックアップは守れる |
| workflow_dispatch の API でこのリポジトリの Publish を起動（PR #9 の形） | 廃止 | fine-grained PAT の作成と期限ごとの入れ替え、producer 側の Environment が要り、設定が重い |
| repository_dispatch | 不採用 | fine-grained PAT に Contents: write が要り、PAT の管理も残る |
| GitHub App | 不採用 | 権限は絞れるが、App の作成と管理が要る（旧設計から省いた理由と同じ） |
| producer にこのリポジトリと同じトークン（両バケットに書ける）を渡す | 不採用 | producer から漏れたときにバックアップまで消せる |

## 受け入れたリスク

| リスク | 内容 | 今の対策 | 見直すきっかけ |
| --- | --- | --- | --- |
| r2.dev の制限 | Cloudflare は r2.dev を開発用とし、レート制限がある | 知っている人だけが使う配布なので当面は足りる見込み | restore が 429 などで失敗するようになったとき |
| 資格情報が2つのフィードで共通 | フィード用の1つの R2 トークンを両方のフィードリポジトリに置いているので、どちらのリポジトリからでも両方のフォルダとバックアップを書き換えられる | ID の接頭辞と他フィードとの重複を workflow で確かめる。フォルダはそれぞれの `feed.config.json` で固定 | 別の人が片方を運用するようになったとき |
| ロックの共有 | `.feedlock` はバケット直下に1つで、ジョブが途中で強制終了すると両方のフィードの書き込みが止まる | [運用手順](operations.md) の「ロックが残ったとき」で解除する | 解除が頻繁に要るようになったとき |
| 手元からの書き込み | 手元の PC から Sleet で書き込むと、Actions の concurrency の外になる | 手元からの書き込みは ateliers-sleet-gui の削除だけにする（AGENTS.md）。GUI も Sleet のロックを取るので、Actions のジョブと同時には書き込まない | なし |
| GUI での削除の記録 | ateliers-sleet-gui での削除は Actions の実行記録に残らない | 実パッケージの削除はユウさんが確かめてから行い、必要ならメモを残す | 削除の履歴をあとから追う必要が出たとき |
| バックアップの置き場所 | バックアップも同じ Cloudflare アカウントの R2 にある。アカウントごと失うと戻せない | 元のパッケージは producer 側のソースから作り直せる | 作り直せないパッケージを置くようになったとき |
| URL とバケット名が分かる | README にバケット名を書いている。公開 URL も ateliers-core などから辿れる | 「積極的には広めない」程度の扱いで、隠すことは目的にしない（12/13 決定）。書き込みは資格情報で守る | なし |
| producer 用トークンの範囲 | Organization secrets は Environment の保護を受けないので、producer のリポジトリに書き込める人は、どのブランチの workflow からでも読み出せる。トークンはバケット単位なので、`ateliers/` だけでなく `atelier-yuu/` も書き換えられる | トークンの対象はバケット `ateliers-nuget-feed` だけにし、バックアップ用バケットには書けないようにする。Secret の Repository access は公開する producer だけに絞る。壊されてもバックアップと producer のソースから戻せる | producer に書き込める人が増えたとき。不審な書き込みに気付いたとき |
| producer の設定の写し | producer の `.github/nuget-feed.config.json` がこのリポジトリの `feed.config.json` とずれると、違うフォルダや接頭辞で公開できてしまう | フォルダや接頭辞を変えるときは両方を直す（AGENTS.md と同じく、ユウさんに確かめてから） | 写しを持つ producer が増えたとき |
| 書き込みの直列化 | producer からの公開は、このリポジトリの concurrency の外で動く | producer 側にも concurrency を置き、リポジトリの間は Sleet のロックで1本ずつにする（2つのフィードの間と同じ） | ロック待ちが目立つようになったとき |
| 公開元は公開リポジトリだけ | Publish は Actions の既定のトークンで取り出すので、private のリポジトリからは pack できない | 今の producer はすべて公開 | private の producer を載せたくなったとき |
| 署名なし | パッケージに署名していない | 取得元は Package Source Mapping で固定する | 外部の利用者が増えたとき |
