---
title: "IGeometry.Disjoint"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "IGeometry メソッド。 このジオメトリが指定されたジオメトリと交差しないかどうかを判定します"
type: docs
weight: 180
url: /ja/net/aspose.gis.geometries/igeometry/disjoint/
---
## IGeometry.Disjoint method

このジオメトリが指定されたジオメトリと離散しているかどうかを判定します。

```csharp
public bool Disjoint(IGeometry other)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| 他 | IGeometry | ジオメトリです。 |

### 戻り値

`true` このジオメトリが別のジオメトリと「空間的に離散」な場合。`false` それ以外の場合。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | ジオメトリの一つが無効であるため、操作を完了できません。 |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) のジオメトリは等価ではありません。同じ空間参照系にジオメトリを変換するために、[`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) を使用できます。 |

## 備考

このメソッドは、DE-9IM 交差行列に基づいてジオメトリが離散しているかどうかをテストします。基本的に、2 つのジオメトリに共通点がないかを確認します。このメソッドは次と同等です：

```csharp
this.Relate(other, "FF*FF****");
```

DE-9IM の詳細については OpenGIS Simple Features Specification を参照してください。

### 関連項目

* method [Intersects](../intersects/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


