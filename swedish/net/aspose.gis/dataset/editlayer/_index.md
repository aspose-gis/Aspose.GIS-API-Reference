---
title: "Dataset.EditLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metod. Öppnar lagret med angivet namn för redigering"
type: docs
weight: 90
url: /sv/net/aspose.gis/dataset/editlayer/
---
## Dataset.EditLayer method

Öppnar lagret med angivet namn för redigering.

```csharp
public abstract VectorLayer EditLayer(string name, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namnet på lagret att redigera. |
| alternativ | DriverOptions | Öppningsalternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Rumsligt referenssystem för nya geometrier. |

### Returvärde

Lagret öppnat för redigering.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Lager med angivet namn finns inte; Options-objektet har en felaktig typ för detta dataset. |
| ArgumentException | Options-objektet har en felaktig typ för detta dataset. |
| ArgumentNullException | Namnet är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av funktionen från lagret. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


