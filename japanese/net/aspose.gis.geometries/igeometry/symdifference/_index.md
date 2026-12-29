---
title: "IGeometry.SymDifference"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry method. このジオメトリと指定されたジオメトリの対称差分を構築します"
type: docs
weight: 330
url: /ja/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

### 関連項目

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


