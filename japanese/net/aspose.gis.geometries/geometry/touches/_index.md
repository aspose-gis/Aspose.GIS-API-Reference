---
title: "Geometry.Touches"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリと指定されたジオメトリが接触しているかどうかを判定します"
type: docs
weight: 430
url: /ja/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

このジオメトリと指定されたジオメトリが接触するかどうかを判定します。

```csharp
public bool Touches(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリと "空間的に接触" している場合。 `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM交差行列の観点からジオメトリが互いに接触しているかどうかをテストします。ジオメトリが互いに接触するのは、少なくとも1つの境界点を共有しているが、内部点を共有していない場合です。つまり、2つの[`LineString`](../../linestring/)が端点を共有しているがセグメントを共有していない場合に接触し、2つのポリゴンが外部または内部リングの一部を共有しているが、内部が重なっていない場合に接触します。このメソッドは次と同等です:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

DE-9IM と「空間的に接触する」関係の詳細については、OpenGIS Simple Features Specification を参照してください。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


