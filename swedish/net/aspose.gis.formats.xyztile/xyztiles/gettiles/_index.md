---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS för .NET API-referens"
description: "XyzTiles‑metod. Laddar tiles efter den rumsliga avgränsningsrutan och zoomnivån."
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Laddar tiles enligt den rumsliga avgränsningsrutan och zoomnivån.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| zoom | Int32 | Zoomnivån för att ladda tiles. Den högsta zoomnivån är 0. De flesta tile‑leverantörer har cirka 22 maximala zoomnivåer. |
| utbredning | Utbredning | Avgränsningsrutan för att ladda tiles. Wgs84‑rumslig referens kommer att användas om den saknas. |

### Returvärde

Web‑tiles‑en.

### Se även

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


