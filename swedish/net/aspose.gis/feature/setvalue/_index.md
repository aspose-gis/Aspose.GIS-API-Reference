---
title: "Feature.SetValue"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Anger ett nytt värde för ett attribut"
type: docs
weight: 100
url: /sv/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Sätter ett nytt värde för ett attribut.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Parameter | Beskrivning |
| --- | --- |
| T | Typen av värdet. |
| attributeName | Namnet på attributet. |
| värde | Värdet på attributet. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Attributnamnet är `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidCastException | Typen av värdet implementerar inte IConvertible. |
| FormatException | Konverteringen misslyckades eftersom värdet har fel format. |
| OverflowException | Konverteringen misslyckades på grund av overflow. |

## Anmärkningar

Denna metod konverterar värdet automatiskt till attributets typ.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


