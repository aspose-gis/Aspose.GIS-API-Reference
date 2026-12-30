---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS for .NET API Referansı"
description: "XyzTiles yöntemi. Döşemeleri mekânsal sınırlama kutusu ve yakınlaştırma seviyesine göre yükler"
type: docs
weight: 40
url: /tr/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Karoları mekânsal sınırlama kutusu ve yakınlaştırma seviyesine göre yükler.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yakınlaştırma | Int32 | Döşemeleri yüklemek için yakınlaştırma seviyesi. En yüksek yakınlaştırma seviyesi 0'dır. Çoğu döşeme sağlayıcısının yaklaşık 22 maksimum yakınlaştırma seviyesi vardır. |
| kapsam | Kapsam | Döşemeleri yüklemek için sınırlama kutusu. Wgs84 mekânsal referansı eksikse kullanılacaktır. |

### Dönüş Değeri

Web döşemeleri.

### Ayrıca Bakınız

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


