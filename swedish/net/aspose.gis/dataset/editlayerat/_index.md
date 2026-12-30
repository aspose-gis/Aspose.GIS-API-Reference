---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metod. Öppnar lagret med angivet namn för redigering"
type: docs
weight: 100
url: /sv/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Öppnar lagret med angivet namn för redigering.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | Int32 | Index för lagret som ska redigeras. |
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


