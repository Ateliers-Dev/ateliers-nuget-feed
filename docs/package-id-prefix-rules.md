# パッケージ ID の接頭辞ルール

- 作成日: 2026-12-13 14:23 (JST)
- 更新日: 2026-12-13 14:23 (JST)
- 作成者: リブラ（Claude Duet）

2026-12-13 にユウさんが決めたルールです。

| フィード | 載せる ID | 例 |
| --- | --- | --- |
| Ateliers-Dev（このリポジトリ、`ateliers/`） | `Ateliers.` で始まる ID | Ateliers.Core |
| Atelier Yuu（atelier-yuu-nuget-feed、`atelier-yuu/`） | `AtelierYuu.` で始まる ID。`Ateliers.` で始まる ID も可 | AtelierYuu.Core |

- 依存の向きは Atelier Yuu → Ateliers-Dev の一方向だけです。`Ateliers.` のパッケージは `AtelierYuu.` のパッケージに依存しません。
- 同じ ID を両方のフィードに載せません。公開の workflow がもう片方のフィードを見て、あれば止めます。
- nuget.org と R2 に同じ ID があってもかまいません（プレリリースは R2、正式版は nuget.org という使い分けを想定）。
- 一度公開した ID とバージョンは上書きしません。直したいときは新しいバージョンで出します。
- `Ateliers.Feed.Smoke` と `AtelierYuu.Feed.Smoke` は動作確認用の予約 ID で、公開してすぐ削除します。

これらは `feed.config.json` の `allowedPrefixes` と `otherFeedFolders` で workflow が確かめます。
