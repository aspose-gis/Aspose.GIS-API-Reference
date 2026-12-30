---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature‑metod. Hämtar värdena för en attributsekvens som en lista."
type: docs
weight: 70
url: /sv/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Hämtar värdena för en attributsekvens som en lista.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parameter | Beskrivning |
| --- | --- |
| T | Önskad typ för värdena. |
| attributeName | Namnet på attributet. |
| separator | En sträng som används för att separera attributnamn och indexvärde i sekvensen. |
| antal | Antal värden att returnera (saknade värden fylls med null) |

### Returvärde

Lista med värden för attribut vars namn skiljer sig åt enligt sekvensens indexvärde.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Attributnamnet är `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidOperationException | Värdet för detta attribut är inte satt för denna funktion. |
| InvalidCastException | Den begärda typen implementerar inte IConvertible. |
| InvalidCastException | Värdet för attributet är `null`, men den begärda typen är en värdetyp. |
| FormatException | Konverteringen misslyckades eftersom värdet har fel format. |
| OverflowException | Konverteringen misslyckades på grund av overflow. |

## Anmärkningar

Detta använder [`GetValue`](../getvalue/) för att hämta ett enskilt värde. Så konverterar metoden värdet automatiskt till den typ som begärs i den generiska typparametern. Om attribut med index 0 inte hittas genereras ett ArgumentException.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


