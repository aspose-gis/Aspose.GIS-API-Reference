---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "SpatialReferenceSystemTransformation メソッド。ジオメトリをソース空間参照系からターゲット空間参照系へ変換します。"
type: docs
weight: 40
url: /ja/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

ジオメトリをソース空間参照系からターゲット空間参照系へ変換します。

```csharp
public Geometry Transform(IGeometry geometry)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ジオメトリ | IGeometry | 変換するジオメトリ。 |

### 戻り値

ターゲット空間参照系の新しいジオメトリ。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | ジオメトリは `null` です。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) が `null` ではなく、[`Source`](../source/) と等価ではありません。 |
| [TransformationException](../../transformationexception/) | 変換に失敗しました。 |

### 関連項目

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


