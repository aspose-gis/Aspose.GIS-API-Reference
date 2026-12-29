---
title: "Geometry.Crosses"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。 このジオメトリと指定されたジオメトリが交差するかどうかを判定します。"
type: docs
weight: 170
url: /ja/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

このジオメトリと指定されたジオメトリが交差しているかどうかを判定します。

```csharp
public bool Crosses(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリと「空間的に交差」している場合。 `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列に基づいてジオメトリが交差しているかどうかをテストします。2 つのジオメトリが交差するのは、共通の内部点がいくつかあるがすべてではなく、交差の次元が少なくとも一方のジオメトリの次元未満である場合です。つまり、2つの[`LineString`](../../linestring/) が交差するのは、'X' の形になるとき、[`LineString`](../../linestring/) と [`Polygon`](../../polygon/) が交差するのは、LineString が Polygon の内部を通過するときです。DE-9IM と「空間的に交差」関係の詳細については OpenGIS Simple Features Specification を参照してください。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


