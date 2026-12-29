---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "GeometryCollection メソッド。指定されたジオメトリをコレクションに追加します"
type: docs
weight: 110
url: /ja/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

指定されたジオメトリをコレクションに追加します。

```csharp
public void Add(IGeometry geometry)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ジオメトリ | IGeometry | 追加するジオメトリ。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |
| ArgumentException | このコレクションはこのタイプのジオメトリを受け付けません。 |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)` このジオメトリのものと、引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) はどちらも `null` ではなく、互いに等しくありません。 |

### 関連項目

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


