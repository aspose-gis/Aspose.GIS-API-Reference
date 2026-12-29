---
title: "IGeometry.SpatiallyContains"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。 このジオメトリが指定されたジオメトリを空間的に含むかどうかを判定します"
type: docs
weight: 310
url: /ja/net/aspose.gis.geometries/igeometry/spatiallycontains/
---
## IGeometry.SpatiallyContains method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列に基づいて、あるジオメトリが別のジオメトリを含むかどうかをテストします。このメソッドは次と同等です：

```csharp
other.Within(this);
```

### 関連項目

* method [Within](../within/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


