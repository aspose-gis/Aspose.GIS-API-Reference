---
title: "CircularString.Item"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "CircularString プロパティ。指定されたインデックスの IPoint を取得または設定します"
type: docs
weight: 90
url: /ja/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

指定されたインデックスの [`IPoint`](../../ipoint/) を取得または設定します。

```csharp
public IPoint this[int index] { get; set; }
```

| パラメーター | 説明 |
| --- | --- |
| インデックス | インデックスです。 |

### Property Value

[`IPoint`](../../ipoint/)です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentOutOfRangeException | インデックスが範囲外です。 |
| ArgumentNullException | 値は `null` です。 |
| ArgumentException | ポイントが空です。 |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)` このジオメトリのものと、引数の [`SpatialReferenceSystem`](../spatialreferencesystem/) はどちらも `null` ではなく、互いに等しくありません。 |

### 関連項目

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


