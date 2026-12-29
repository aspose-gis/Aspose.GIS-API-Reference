---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリの周囲にバッファ領域を計算します"
type: docs
weight: 210
url: /ja/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

このジオメトリの周囲にバッファ領域を計算します。

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| distance | Double | バッファ領域の幅。 |
| quadrantSegments | Int32 | 90 度の曲率を近似するために使用されるセグメント数。この数が大きいほど曲線の近似精度が向上します。デフォルトは 30 です。 |

### 戻り値

このジオメトリから指定された距離以内にあるすべての点を表すジオメトリです。結果の型は [`Null`](../null/)、[`IPolygon`](../../ipolygon/) または [`IMultiPolygon`](../../imultipolygon/) のいずれかです。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | このジオメトリは無効であるため、操作を完了できません。 |
| ArgumentOutOfRangeException | Quadrant セグメント数が 0 以下です。 |

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


