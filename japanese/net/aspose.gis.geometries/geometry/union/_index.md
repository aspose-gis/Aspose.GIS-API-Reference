---
title: "Geometry.Union"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリと指定されたジオメトリを結合します"
type: docs
weight: 440
url: /ja/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

このジオメトリと指定されたジオメトリを結合します。

```csharp
public IGeometry Union(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | 結合対象のジオメトリ。 |

### 戻り値

このジオメトリと引数のユニオンを表すジオメトリ。結果のジオメトリは、このジオメトリまたは引数に存在する点集合を含みます。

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


