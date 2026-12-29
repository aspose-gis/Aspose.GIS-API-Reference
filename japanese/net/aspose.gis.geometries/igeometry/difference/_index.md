---
title: "IGeometry.Difference"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。 指定されたジオメトリをこのジオメトリから減算します"
type: docs
weight: 170
url: /ja/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

指定されたジオメトリをこのジオメトリから減算します。

```csharp
public IGeometry Difference(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | 減算するジオメトリです。 |

### 戻り値

このジオメトリと引数との差分を表すジオメトリです。結果のジオメトリは、このジオメトリに存在し、引数には存在しない点集合を含みます。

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


