---
title: "Geometry.SymDifference"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリと指定されたジオメトリの対称差を構築します"
type: docs
weight: 380
url: /ja/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

このジオメトリと指定されたジオメトリの対称差を作成します。

```csharp
public IGeometry SymDifference(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | 対称差を計算するジオメトリ。 |

### 戻り値

このジオメトリと引数の対称差を表すジオメトリ。結果のジオメトリは、いずれか一方にのみ存在し、両方に同時に存在しない点集合を含みます。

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


