---
title: "RasterLayer.Warp"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterLayer メソッド。ラスタ層を別のものへワープさせます"
type: docs
weight: 210
url: /ja/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

ラスタ レイヤーを別のものにワープします。

```csharp
public RasterLayer Warp(WarpOptions options)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| オプション | WarpOptions | 再投影手順のオプションです。 |

### 戻り値

ワープされたラスタ層です。

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は null にできません。パラメーター名: options。 |
| ArgumentException | 不明なソース空間参照系です。 |
| InvalidOperationException | 元のレイヤーは別の WarpRasterLayer にできません。 |

### 関連項目

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


