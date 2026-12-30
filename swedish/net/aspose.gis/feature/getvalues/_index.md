---
title: "Feature.GetValues"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Returnerar värdena för alla attribut i en array."
type: docs
weight: 50
url: /sv/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Returnerar värdena för alla attribut i en array.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värden | Object[] | Arrayen som attributvärdena ska kopieras till. |
| defaultValue | Object | Värdet att returnera om attributvärdet saknas (ej satt). Standardvärdet är `null`. Överväg att använda 'DBNull.Value' för att skilja mellan 'ej satt' och '`null`'-värden. |

### Returvärde

Ett antal attribut kopierade.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| InvalidOperationException | Attributet är inte låst. |

## Anmärkningar

Värdeattributen för funktionen kopieras till värdearrayen som skickas som parameter. För attribut med odefinierat värde returneras den angivna 'unsetValue'-parametern. Längden på värdearrayen behöver inte matcha antalet attribut i funktionen. Om arrayens längd är större än antalet attribut kopieras alla attributvärden till arrayen; om den är kortare kopieras endast så många attributvärden som arrayens längd, med början vid attributvärdet med ordinal 0.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


