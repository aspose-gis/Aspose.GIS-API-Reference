---
title: "SpatialReferenceSystem.TryCreateFromEpsg"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystem メソッド。指定された EPSG コードに基づいて空間参照系を作成します。"
type: docs
weight: 400
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/
---
## SpatialReferenceSystem.TryCreateFromEpsg method

指定された EPSG コードに基づく空間参照系を作成します。

```csharp
public static bool TryCreateFromEpsg(int epsg, out SpatialReferenceSystem value)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| epsg | Int32 | 空間参照系の EPSG コード。 |
| 値 | SpatialReferenceSystem& | このメソッドが `true` を返す場合、指定された EPSG コードを持つ SRS が含まれます。そうでない場合は `null` が含まれます。 |

### 戻り値

指定された EPSG コードが既知で SRS が作成された場合は `true`、それ以外は `false`。

### 関連項目

* method [CreateFromEpsg](../createfromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


