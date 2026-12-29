---
title: "Geometry.Covers"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。 このジオメトリが指定されたジオメトリをカバーしているかどうかを判定します"
type: docs
weight: 160
url: /ja/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

このジオメトリが指定されたジオメトリを覆っているかどうかを判定します。

```csharp
public bool Covers(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリを "空間的にカバー" している場合。 `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは DE-9IM 交差行列に基づき、あるジオメトリが別のジオメトリをカバーしているかをテストします。ジオメトリが別のジオメトリのすべての点を含む場合、前者は後者をカバーするとみなされます。このメソッドは [`SpatiallyContains`](../../igeometry/spatiallycontains/) と似ていますが、内部点と境界点を区別しないため、`true` を返す頻度が高くなります。したがって、ジオメトリ A がジオメトリ B の境界上にある場合、[`SpatiallyContains`](../../igeometry/spatiallycontains/) は `false` を返しますが、このメソッドは `true` を返します。このメソッドは次と同等です:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### 関連項目

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


