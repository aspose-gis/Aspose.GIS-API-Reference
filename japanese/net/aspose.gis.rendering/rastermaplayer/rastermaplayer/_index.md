---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterMapLayer コンストラクタ。新しいインスタンスを作成します"
type: docs
weight: 10
url: /ja/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

新しいインスタンスを作成します。

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| レイヤー | RasterLayer | ラスターレイヤー。 |
| colorizer | RasterColorizer | レイヤーをレンダリングするために使用するシンボライザ。`null` の場合、デフォルトのカラライザが使用されます。 |
| keepOpen | Boolean | `true` は、[`VectorMapLayer`](../../vectormaplayer/) オブジェクトが破棄された後もレイヤーを開いたままにします。`false` の場合は閉じます。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | レイヤーは `null` です。 |

### 関連項目

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


