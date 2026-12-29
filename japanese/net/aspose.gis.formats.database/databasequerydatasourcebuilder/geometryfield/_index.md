---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "DatabaseQueryDataSourceBuilder メソッド。ジオメトリが抽出されるフィールドの名前を構成します"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

ジオメトリが抽出されるフィールドの名前を設定します。

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 名前 | String | gemetry フィールドの名前。 |

### 戻り値

[`DatabaseQueryDataSourceBuilder`](../)

## 備考

現在サポートされているバイナリ形式は、データベース側では ST_AsBinary、ST_AsWKB、ST_AsEWKB メソッドです。また、すでに srs id（srid）を含む Extended WKB 以外のメソッドを使用する場合は、srid 情報を含む追加フィールドを使用し、[`SridField`](../sridfield/) で設定する必要があります。

### 関連項目

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


