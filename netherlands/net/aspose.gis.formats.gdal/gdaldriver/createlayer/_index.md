---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GdalDriver methode. Maakt een laag en opent deze om nieuwe objecten toe te voegen"
type: docs
weight: 40
url: /nl/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

Maakt een laag aan en opent deze voor het toevoegen van nieuwe objecten.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | De laag bestaat al. |
| NotSupportedException | Ruimtelijk referentiesysteem wordt niet ondersteund door de driver. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)


