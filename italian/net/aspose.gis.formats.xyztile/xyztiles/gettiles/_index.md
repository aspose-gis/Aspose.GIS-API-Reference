---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo XyzTiles. Carica i tile tramite il riquadro di delimitazione spaziale e il livello di zoom"
type: docs
weight: 40
url: /it/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Carica le tessere in base al riquadro spaziale e al livello di zoom.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| zoom | Int32 | Il livello di zoom per caricare i tile. Il livello di zoom più alto è 0. La maggior parte dei fornitori di tile ha circa 22 livelli di zoom massimi. |
| estensione | Estensione | Il riquadro di delimitazione per caricare i tile. Il riferimento spaziale Wgs84 verrà utilizzato se mancante. |

### Valore di ritorno

I tile web.

### Vedi anche

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


