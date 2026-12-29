---
title: "Map.Extent"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Map プロパティ。マップをレンダリングするための境界を指定します。null に設定した場合、レンダリング中にすべてのレイヤーのすべてのジオメトリを含むように範囲が計算されます。"
type: docs
weight: 40
url: /ja/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

描画するマップの境界を指定します。`null` に設定した場合、レンダリング中に全レイヤーのすべてのジオメトリを含むように範囲が計算されます。

```csharp
public Extent Extent { get; set; }
```

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) は `false` です。[`Width`](../../../aspose.gis/extent/width/) は 0 以下です。[`Height`](../../../aspose.gis/extent/height/) は 0 以下です。[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) は `null` です。 |

## 備考

範囲の空間参照系がマップの空間参照系と等しくない場合、レンダリング中に範囲は対象の空間参照系に変換されます。

### 関連項目

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


