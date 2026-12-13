# 利用側の nuget.config

- 作成日: 2026-12-13 14:23 (JST)
- 更新日: 2026-12-13 14:23 (JST)
- 作成者: リブラ（Claude Duet）

Ateliers のパッケージを使うプロジェクトでは、ソリューションの直下に次の `nuget.config` を置きます。
`<フィードの URL>` は個別に伝える R2 の公開 URL です（末尾の `/` まで含む）。

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
    <add key="ateliers" value="<フィードの URL>ateliers/index.json" />
  </packageSources>
  <packageSourceMapping>
    <packageSource key="ateliers">
      <package pattern="Ateliers.*" />
    </packageSource>
    <packageSource key="nuget.org">
      <package pattern="*" />
    </packageSource>
  </packageSourceMapping>
</configuration>
```

- Package Source Mapping で、`Ateliers.` で始まる ID はこのフィードから、それ以外は nuget.org から取ります。
- 認証は要りません。
- 同じ ID の正式版を nuget.org からも取りたいときは、nuget.org 側にも `Ateliers.*` を足します。どちらに置いた版かは、バージョンのプレリリース部分（`-preview.N` など）で見分けます。
- Atelier Yuu のパッケージも使うときは、`<フィードの URL>atelier-yuu/index.json` を別のキーで足し、`AtelierYuu.*` を割り当てます。

参照の例:

```xml
<PackageReference Include="Ateliers.Core" Version="0.3.0-preview.*" />
```
