---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Dataset-methode. Opent de laag op de opgegeven index voor lezen"
type: docs
weight: 140
url: /nl/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Opent de laag op de opgegeven index voor lezen.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| index | Int32 | Index van de te openen laag. |
| opties | DriverOptions | Openingsopties. |

### Retourwaarde

De laag geopend voor lezen.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Opties-object heeft een onjuist type voor deze dataset. |
| ArgumentOutOfRangeException | Index ligt buiten bereik |
| ArgumentException | Opties-object heeft een onjuist type voor deze dataset. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit de laag. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


