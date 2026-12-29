---
title: "VectorLayer.Item"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer-eigenschap. Haalt de Feature op op de opgegeven index"
type: docs
weight: 70
url: /nl/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Haalt de [`Feature`](../../feature/) op op de opgegeven index.

```csharp
public virtual Feature this[int index] { get; }
```

| Parameter | Beschrijving |
| --- | --- |
| index | De index van de feature. |

### Property Value

De [`Feature`](../../feature/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | wordt gegooid als de laag alleen-wegschrijven is geopend. |
| ArgumentOutOfRangeException | Index is buiten het bereik. |
| [GisException](../../gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


