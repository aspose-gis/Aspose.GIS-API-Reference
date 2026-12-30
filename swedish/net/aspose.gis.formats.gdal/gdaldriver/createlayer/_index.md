---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "GdalDriver metod. Skapar ett lager och öppnar det för att lägga till nya funktioner"
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |
| NotSupportedException | Spatial referenssystem stöds inte av drivrutinen. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)


