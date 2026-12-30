---
title: "Feature.SetValues"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Anger nya värden för alla attribut. Överväg även att använda CopyValues-metoden för att effektivisera att sätta värden i ett anrop"
type: docs
weight: 120
url: /sv/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Anger nya värden för alla attribut. Överväg även att använda [`CopyValues`](../copyvalues/) metod för att effektivisera att sätta värden i ett anrop.

```csharp
public int SetValues(object[] values)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värden | Object[] | Arrayen med nya värden. |

### Returvärde

Antalet attributvärden som satts.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet får inte vara `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidCastException | Typen av värdet implementerar inte IConvertible. |
| FormatException | Konverteringen misslyckades eftersom värdet har fel format. |
| OverflowException | Konverteringen misslyckades på grund av overflow. |

## Anmärkningar

Denna metod konverterar varje värde automatiskt till attributets typ. Längden på värdearrayen behöver inte matcha antalet attribut i funktionen. Om arrayens längd är större än antalet attribut kopieras alla arrayvärden till attributen; om den är kortare kopieras endast så många värden som arrayens längd till attributen, med början vid attributvärdet med ordinal 0.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


