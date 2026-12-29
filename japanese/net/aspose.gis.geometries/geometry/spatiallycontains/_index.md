---
title: "Geometry.SpatiallyContains"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Geometry メソッド。指定されたジオメトリがこのジオメトリに空間的に含まれるかどうかを判定します。"
type: docs
weight: 360
url: /ja/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

このジオメトリが指定されたジオメトリを空間的に含むかどうかを判定します。

```csharp
public bool SpatiallyContains(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリを「空間的に含む」場合。`false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | ジオメトリの [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) が等価ではありません。同じ空間参照系にジオメトリを変換するには、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列に基づいて、あるジオメトリが別のジオメトリを含むかどうかをテストします。このメソッドは次と同等です：

```csharp
other.Within(this);
```

### 関連項目

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


