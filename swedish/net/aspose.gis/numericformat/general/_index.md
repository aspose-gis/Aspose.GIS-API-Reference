---
title: "NumericFormat.General"
second_title: "Aspose.GIS för .NET API-referens"
description: "NumericFormat-metoden. Konverterar ett tal till den mer kompakta av antingen fastpunkt- eller vetenskaplig notation beroende på talets typ och om en precision specificerare finns. Rekommenderas att använda"
type: docs
weight: 30
url: /sv/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Konverterar ett tal till den mer kompakta av antingen fastpunkt- eller vetenskaplig notation, beroende på talets typ och om en precision specificerare finns. Rekommenderas att använda.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| precision | Int32 | Precisionen definierar det maximala antalet signifikanta siffror som kan förekomma i resultatsträngen. Om precisionen är noll används värdet "15". Den maximalt tillgängliga precisionen är "17". |

### Returvärde

Den allmänna formatangivaren.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antalet signifikanta siffror är mindre än 0 eller större än 17. |

## Anmärkningar

Intern kod genererar talsträngar för WKT via: coordinate.ToString("G", CultureInfo.InvariantCulture).

### Se även

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


