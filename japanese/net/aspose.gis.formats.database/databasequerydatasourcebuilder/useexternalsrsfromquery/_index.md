---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "DatabaseQueryDataSourceBuilder メソッド。 Aspose.GIS ライブラリに事前インストールされているデータをバイパスし、サードパーティの空間参照系データを使用するようデータソースを構成できます。"
type: docs
weight: 60
url: /ja/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

データ ソースを構成してサードパーティの空間参照系データを使用できるようにし、Aspose.GIS ライブラリに事前インストールされているデータをバイパスします。

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| srsQuery | String | フィーチャ取得のメインクエリで使用される追加の空間座標系に関する情報を取得するクエリ。 |

### 戻り値

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## 備考

データベースから事前に抽出された空間参照系リストに存在せず、メインクエリで使用されている場合、ライブラリは組み込みの srs を使用しようとすることを知っておくことが重要です。クエリ例: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### 関連項目

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


