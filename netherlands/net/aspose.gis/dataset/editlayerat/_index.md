---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Dataset methode. Opent de laag met de opgegeven naam voor bewerking"
type: docs
weight: 100
url: /nl/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Opent de laag met opgegeven naam voor bewerken.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| index | Int32 | Index van de laag die moet worden bewerkt. |
| opties | DriverOptions | Openingsopties. |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem voor nieuwe geometrieën. |

### Retourwaarde

De laag geopend voor bewerking.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Laag met opgegeven naam bestaat niet; Opties-object heeft een onjuist type voor deze dataset. |
| ArgumentException | Opties-object heeft een onjuist type voor deze dataset. |
| ArgumentNullException | De naam is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit de laag. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


