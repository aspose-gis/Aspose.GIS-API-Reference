---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。このジオメトリが指定されたジオメトリと重なるかどうかを判定します。"
type: docs
weight: 290
url: /ja/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

このジオメトリが指定されたジオメトリと重なるかどうかを判定します。

```csharp
public bool Overlaps(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` はこのジオメトリが別のジオメトリと「空間的に重なる」場合です。`false` はそれ以外です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列の観点からジオメトリが重なるかどうかをテストします。ジオメトリがいくつかの内部点は共有するがすべてではなく、ジオメトリの交差がジオメトリ自身と同じ次元である場合、二つのジオメトリは重なります。二つの Point ジオメトリまたは二つの Surface ジオメトリに対して、このメソッドは次と同等です：

```csharp
this.Relate(other, "T*T***T**");
```

二つの Line ジオメトリに対して、このメソッドは次と同等です：

```csharp
this.Relate(other, "1*T***T**");
```

次元が等しくない二つのジオメトリ（[`Dimension`](../../igeometry/dimension/)）に対して、このメソッドは常に `false` を返します。DE-9IM と「空間的に重なる」関係の詳細については、OpenGIS Simple Features Specification を参照してください。

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


