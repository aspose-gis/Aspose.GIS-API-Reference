---
title: "IGeometry.Intersection"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。 このジオメトリと指定されたジオメトリの交差を作成します"
type: docs
weight: 260
url: /ja/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

このジオメトリと指定されたジオメトリの交差を作成します。

```csharp
public IGeometry Intersection(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | 交差を計算するためのジオメトリ。 |

### 戻り値

このジオメトリと引数の交差を表すジオメトリ。結果のジオメトリは、このジオメトリと引数の両方に存在する点集合を含みます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | *other* は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


