---
title: "IGeometry.CoveredBy"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry method. このジオメトリが指定されたジオメトリに覆われているかどうかを判定します"
type: docs
weight: 140
url: /ja/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

このジオメトリが指定されたジオメトリに覆われているかどうかを判定します。

```csharp
public bool CoveredBy(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリによって "spatially covered by" されている場合。 `false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列の観点から、あるジオメトリが別のジオメトリによってカバーされているかどうかをテストします。このメソッドは次と同等です:

```csharp
other.Covers(this);
```

### 関連項目

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


