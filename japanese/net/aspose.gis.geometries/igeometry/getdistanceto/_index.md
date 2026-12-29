---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。 このジオメトリと指定されたジオメトリ間の最小距離を計算します"
type: docs
weight: 230
url: /ja/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

このジオメトリと指定されたジオメトリ間の最小距離を計算します。

```csharp
public double GetDistanceTo(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | 距離を測定するジオメトリです。 |

### 戻り値

両方のジオメトリが [`IsEmpty`](../isempty/) でない場合、ジオメトリ間の最も近い点同士の距離が返されます。少なくとも一方が空の場合、-1 が返されます。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


