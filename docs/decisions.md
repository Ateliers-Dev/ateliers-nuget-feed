# 決定記録

- 作成日: 2026-12-13 20:00 (JST)
- 更新日: 2026-12-15 14:30 (JST)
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
| producer が GitHub App で中央へ dispatch し、artifact を App で読む | フィード側の Publish が、取り出すリポジトリとブランチかタグを指定して pack する。手動実行のほか、ateliers-core のタグの push から起動する（下の「producer からの起動」） | 配布経路を先に成立させ、App の作成と管理を省ける。pack はフィード側でするので artifact の受け渡しも要らない |
| 公開・削除の履歴を制御用バケットに保存 | Actions の実行記録と Summary を履歴とする | 追加のバケットと資格情報が要らない |
| owner ごとに別の配布基盤 | 1つのバケットの中で `ateliers/` と `atelier-yuu/` のフォルダに分ける | バケットと資格情報の管理を1組にできる（12/13 決定） |
| nuget.org と同じ ID を置かない | 同じ ID があってもよい。プレリリースは R2、正式版は nuget.org を想定 | どちらも自分で管理するフィードで、なりすましの心配が小さい（12/13 決定） |
| 独自ドメインで配る | r2.dev の公開 URL で配る | ateliers.dev の DNS はムームードメインで、独自ドメインには有料プランが要る（12/13 決定） |
| リリースは書き換えない固定タグだけ | 固定タグ（`v1.0.0` など）と Release を作り、呼び出し側が参照する `v1` は最新の v1.x へ付け直す | 呼び出し側を書き換えずに修正を届けつつ、各版は固定で残せる（12/13 決定） |

そのまま引き継いだ判断:

- 一度公開した ID とバージョンは上書きしない。直すときは新しいバージョンで出す。
- フィードは匿名で読め、書き込みの資格情報は owner のフィードリポジトリだけに置く。
- 外部の action は full commit SHA で固定し、権限は最小にする。
- 公開 URL も含めて Secret に置き、ログではマスクされる状態を保つ。
- 削除後の確認は、対象の ID とバージョンの NU1101 か NU1102 だけを合格とする。

## producer からの起動

2026-12-15 のユウさんの依頼で、ateliers-core でタグを push したら Publish が自動で動く形にしました。2つのリポジトリをまたいで手で操作する手間をなくすためです。

- ateliers-core の CI/CD Pipeline が、`v<版>` のタグの push でテストと pack の確認をしたあと、このリポジトリの `publish.yml` を workflow_dispatch の API（ref は main）で起動する。source-ref はそのタグ、version はタグの版。
- 起動の前に producer 側で、タグの版と csproj の `Version` が同じこと、タグのコミットが main に入っていることを確かめる。
- 起動に使うのは、このリポジトリだけを対象にした fine-grained PAT（Actions: write と必須の Metadata: read）。ateliers-core の Environment `nuget-feed-dispatch`（Tag の規則 `v*`）の Secret `NUGET_FEED_DISPATCH_TOKEN` にだけ置く。R2 の資格情報はこれまでどおり Environment `r2-production` にだけ置き、producer には渡さない。
- 正式版のタグ（例 `v0.3.0`）も R2 に公開する。同じ ID と版が nuget.org にあってもよい（上の表）。

比べた方式:

| 方式 | 採否 | 理由 |
| --- | --- | --- |
| workflow_dispatch の API で `publish.yml` を起動 | 採用 | fine-grained PAT の権限が Actions: write で足り、このリポジトリのコードや workflow を書き換えられない。既存の Publish の入力をそのまま使え、手動実行と同じ経路になる |
| repository_dispatch | 不採用 | fine-grained PAT に Contents: write が要る。漏れると workflow を書き換えて R2 の資格情報を読み出す道が開くので、起動だけの権限として大きすぎる |
| producer から reusable workflow を直接呼ぶ | 不採用 | R2 の資格情報を producer に置くことになり、`feed.config.json` と concurrency もフィードリポジトリ単位で働かなくなる |
| GitHub App | 不採用 | 権限は絞れるが、App の作成と管理が要る（旧設計から省いた理由と同じ） |

## 受け入れたリスク

| リスク | 内容 | 今の対策 | 見直すきっかけ |
| --- | --- | --- | --- |
| r2.dev の制限 | Cloudflare は r2.dev を開発用とし、レート制限がある | 知っている人だけが使う配布なので当面は足りる見込み | restore が 429 などで失敗するようになったとき |
| 資格情報が2つのフィードで共通 | 1つの R2 トークンを両方のリポジトリに置いているので、どちらのリポジトリからでも両方のフォルダとバックアップを書き換えられる | ID の接頭辞と他フィードとの重複を workflow で確かめる。フォルダはそれぞれの `feed.config.json` で固定 | 別の人が片方を運用するようになったとき |
| ロックの共有 | `.feedlock` はバケット直下に1つで、ジョブが途中で強制終了すると両方のフィードの書き込みが止まる | [運用手順](operations.md) の「ロックが残ったとき」で解除する | 解除が頻繁に要るようになったとき |
| 手元からの書き込み | 手元の PC から Sleet で書き込むと、Actions の concurrency の外になる | 手元からの書き込みは ateliers-sleet-gui の削除だけにする（AGENTS.md）。GUI も Sleet のロックを取るので、Actions のジョブと同時には書き込まない | なし |
| GUI での削除の記録 | ateliers-sleet-gui での削除は Actions の実行記録に残らない | 実パッケージの削除はユウさんが確かめてから行い、必要ならメモを残す | 削除の履歴をあとから追う必要が出たとき |
| バックアップの置き場所 | バックアップも同じ Cloudflare アカウントの R2 にある。アカウントごと失うと戻せない | 元のパッケージは producer 側のソースから作り直せる | 作り直せないパッケージを置くようになったとき |
| URL とバケット名が分かる | README にバケット名を書いている。公開 URL も ateliers-core などから辿れる | 「積極的には広めない」程度の扱いで、隠すことは目的にしない（12/13 決定）。書き込みは資格情報で守る | なし |
| 起動用トークンの権限 | Actions: write は Publish だけでなく Delete や Restore など、このリポジトリのどの workflow も起動できる。トークンが漏れると、確認欄を埋めた削除も起動できる | トークンは ateliers-core の Environment `nuget-feed-dispatch`（Tag の規則 `v*`）にだけ置き、対象はこのリポジトリだけ、期限付きで作る。実行はすべて Actions の記録に残り、消された版はバックアップか producer のソースから戻せる | 不審な実行が記録に出たとき。Delete や Restore を承認制にしたくなったとき |
| 公開元は公開リポジトリだけ | Publish は Actions の既定のトークンで取り出すので、private のリポジトリからは pack できない | 今の producer はすべて公開 | private の producer を載せたくなったとき |
| 署名なし | パッケージに署名していない | 取得元は Package Source Mapping で固定する | 外部の利用者が増えたとき |
