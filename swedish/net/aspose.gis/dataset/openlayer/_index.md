---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metod. Öppnar lagret med angivet namn för läsning"
type: docs
weight: 130
url: /sv/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Öppnar lagret med angivet namn för läsning.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på lagret som ska öppnas. |
| alternativ | DriverOptions | Öppningsalternativ. |

### Returvärde

Lagret öppnat för läsning.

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


