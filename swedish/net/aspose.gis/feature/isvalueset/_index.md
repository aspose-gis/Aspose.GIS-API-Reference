---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Kontrollerar om attributvärdet är satt i denna feature"
type: docs
weight: 90
url: /sv/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Kontrollerar om attributvärdet är satt i detta objekt.

```csharp
public bool IsValueSet(string attributeName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| attributeName | String | Namnet på attributet. |

### Returvärde

`true` om värdet för det angivna attributet är satt; annars `false`.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Attributet är inte låst. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| ArgumentNullException | Attributnamnet är `null`. |

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


