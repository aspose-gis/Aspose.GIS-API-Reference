---
title: "SpatialReferenceSystem.CreateFromEpsg"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。指定された EPSG コードに基づいて空間参照系を作成します。"
type: docs
weight: 10
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/
---
## SpatialReferenceSystem.CreateFromEpsg method

指定された EPSG コードに基づく空間参照系を作成します。

```csharp
public static SpatialReferenceSystem CreateFromEpsg(int epsg)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| epsg | Int32 | 空間参照系の EPSG コード。 |

### 戻り値

指定された EPSG コードを持つ新しい空間参照系。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | 引数が正の数ではありません。 |
| NotSupportedException | 指定された EPSG コードは不明です。 |

### 関連項目

* method [TryCreateFromEpsg](../trycreatefromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


