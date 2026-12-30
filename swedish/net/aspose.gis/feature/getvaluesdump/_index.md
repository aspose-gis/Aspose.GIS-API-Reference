---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature‑metod. Returnerar värdena för alla attribut i en array. Överväg att använda GetValues‑metoden för att undvika extra minnesallokering."
type: docs
weight: 60
url: /sv/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Returnerar värdena för alla attribut i en array. Överväg att använda [`GetValues`](../getvalues/)‑metoden för att undvika extra minnesallokering.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| defaultValue | Object | Värdet att returnera om attributvärdet saknas (ej satt). Standardvärdet är `null`. Överväg att använda 'DBNull.Value' för att skilja mellan 'ej satt' och '`null`'-värden. |

### Returvärde

En ny array att kopiera attributvärdena till.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| InvalidOperationException | Attributet är inte låst. |

## Anmärkningar

Värdeattributen för funktionen kopieras till värdearrayen som skickas som parameter. För attribut med odefinierat värde returneras den angivna 'unsetValue'-parametern.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


