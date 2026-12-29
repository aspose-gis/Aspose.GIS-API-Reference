---
title: "XyzTiles.GetTiles"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "XyzTiles methode. Laadt tegels op basis van de ruimtelijke begrenzingsbox en zoomniveau"
type: docs
weight: 40
url: /nl/net/aspose.gis.formats.xyztile/xyztiles/gettiles/
---
## XyzTiles.GetTiles method

Laadt tegels op basis van de ruimtelijke begrenzingsbox en zoomniveau.

```csharp
public IEnumerable<WebTile> GetTiles(int zoom, Extent extent)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| zoom | Int32 | Het zoomniveau voor het laden van tegels. Het hoogste zoomniveau is 0. De meeste tegelproviders hebben ongeveer 22 maximale zoomniveaus. |
| extent | Extent | De begrenzingsbox om tegels te laden. De Wgs84 ruimtelijke referentie wordt gebruikt als deze ontbreekt. |

### Retourwaarde

De webtegels.

### Zie ook

* class [WebTile](../../../aspose.gis.raster.web/webtile/)
* class [Extent](../../../aspose.gis/extent/)
* class [XyzTiles](../)
* namespace [Aspose.Gis.Formats.XyzTile](../../xyztiles/)
* assembly [Aspose.GIS](../../../)


