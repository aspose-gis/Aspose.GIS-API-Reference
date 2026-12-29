---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリの凸包を計算します"
type: docs
weight: 230
url: /ja/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

このジオメトリの凸包を計算します。

```csharp
public IGeometry GetConvexHull()
```

### 戻り値

このジオメトリの凸包を表すジオメトリです。ジオメトリに点がまったくない場合、結果は [`Null`](../null/) です。点が 1 つだけの場合、結果はその点です。点が 2 つだけの場合、結果はその点を持つ [`ILineString`](../../ilinestring/) です。点が 3 つ以上ある場合、結果はすべてのジオメトリ点を囲む凸包を表す [`ILinearRing`](../../ilinearring/) です。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


