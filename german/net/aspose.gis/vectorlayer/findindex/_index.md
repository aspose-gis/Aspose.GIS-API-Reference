---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "VectorLayer-Methode. Sucht nach einem Feature-Index gemäß der Bedingung."
type: docs
weight: 140
url: /de/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Suche nach einem [`Feature`](../../feature/)-Index gemäß der Bedingung.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| match | Func`2 | Prädikat für die Suche. |

### Rückgabewert

Der nullbasierte Index des ersten Vorkommens eines [`Feature`](../../feature/), das die durch *match* definierten Bedingungen erfüllt, falls gefunden; andernfalls -1.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Falls das Prädikat null ist. |

### Siehe auch

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


