---
title: "Geometry.Intersection"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリと指定されたジオメトリとの交差を構築します"
type: docs
weight: 270
url: /ja/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

このジオメトリと指定されたジオメトリの交差を作成します。

```csharp
public IGeometry Intersection(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | 交差を計算するためのジオメトリ。 |

### 戻り値

このジオメトリと引数の交差を表すジオメトリ。結果のジオメトリは、このジオメトリと引数の両方に存在する点集合を含みます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | *other* は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


