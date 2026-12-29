---
title: "XyzTiles.GetTiles"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode XyzTiles. Memuat ubin berdasarkan kotak pembatas spasial dan tingkat zoom"
type: docs
weight: 40
url: /id/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Memuat ubin berdasarkan kotak pembatas spasial dan tingkat zoom.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| zoom | Int32 | Tingkat zoom untuk memuat ubin. Tingkat zoom tertinggi adalah 0. Kebanyakan penyedia ubin memiliki sekitar 22 tingkat zoom maksimum. |
| extent | Extent | Kotak pembatas untuk memuat ubin. Referensi spasial Wgs84 akan digunakan jika tidak disertakan. |

### Nilai Kembali

Ubin web.

### Lihat Juga

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


