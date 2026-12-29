---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "XyzTiles メソッド。空間バウンディングボックスとズームレベルでタイルを読み込みます"
type: docs
weight: 40
url: /ja/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

空間バウンディングボックスとズームレベルでタイルをロードします。

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ズーム | Int32 | タイルを読み込むためのズームレベルです。最高ズームレベルは 0 です。ほとんどのタイルプロバイダーは最大で約 22 のズームレベルを持ちます。 |
| 範囲 | 範囲 | タイルを読み込むためのバウンディングボックスです。Wgs84 空間参照が指定されていない場合に使用されます。 |

### 戻り値

ウェブタイルです。

### 関連項目

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


