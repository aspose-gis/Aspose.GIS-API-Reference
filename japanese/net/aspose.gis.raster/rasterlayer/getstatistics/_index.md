---
title: "RasterLayer.GetStatistics"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RasterLayer メソッド。カウント、合計、平均、最小、最大からなる要約統計を計算します"
type: docs
weight: 160
url: /ja/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

カウント、合計、平均、最小、最大からなる要約統計量を計算します。

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| bandIndex | Int32 | バンドのインデックスです。番号は0から始まります。 |
| excludeNodataValue | ブール | 'nodata' 値を除外できるようにします。'excludeNodataValue' が false に設定されている場合、すべてのピクセルが対象となります。 |

### 戻り値

要約統計です。

### 関連項目

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


