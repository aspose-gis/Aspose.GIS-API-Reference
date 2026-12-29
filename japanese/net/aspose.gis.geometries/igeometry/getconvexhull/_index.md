---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。このジオメトリの凸包を計算します"
type: docs
weight: 220
url: /ja/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

このジオメトリの凸包を計算します。

```csharp
public IGeometry GetConvexHull()
```

### 戻り値

このジオメトリの凸包を表すジオメトリです。ジオメトリに点がない場合、結果は [`Null`](../../geometry/null/) です。点が1つだけの場合、結果はその点です。点が2つだけの場合、結果はその点を持つ [`ILineString`](../../ilinestring/) です。点が3つ以上ある場合、結果はすべてのジオメトリ点を囲む凸包を表す [`ILinearRing`](../../ilinearring/) です。

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


