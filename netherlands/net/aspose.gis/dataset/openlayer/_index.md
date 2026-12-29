---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Dataset-methode. Opent de laag met de opgegeven naam voor lezen"
type: docs
weight: 130
url: /nl/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Opent de laag met opgegeven naam voor lezen.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van de te openen laag. |
| opties | DriverOptions | Openingsopties. |

### Retourwaarde

De laag geopend voor lezen.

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


