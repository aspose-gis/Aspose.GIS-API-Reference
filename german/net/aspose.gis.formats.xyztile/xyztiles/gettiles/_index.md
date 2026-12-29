---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "XyzTiles-Methode. Lädt Kacheln anhand der räumlichen Begrenzungsbox und des Zoom‑Levels."
type: docs
weight: 40
url: /de/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Lädt Kacheln anhand des räumlichen Begrenzungsrahmens und des Zoom‑Levels.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Zoom | Int32 | Der Zoom‑Level zum Laden von Kacheln. Der höchste Zoom‑Level ist 0. Die meisten Kachel‑Anbieter haben etwa 22 maximale Zoom‑Levels. |
| Ausdehnung | Ausdehnung | Die Begrenzungsbox zum Laden von Kacheln. Die räumliche Referenz Wgs84 wird verwendet, falls sie fehlt. |

### Rückgabewert

Die Webkacheln.

### Siehe auch

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


