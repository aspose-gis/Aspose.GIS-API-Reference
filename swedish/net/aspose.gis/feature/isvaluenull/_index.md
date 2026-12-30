---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Avgör om det angivna attributet har explicit satts till null-värde"
type: docs
weight: 80
url: /sv/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Bestämmer om det angivna attributet har satts explicit till `null`.

```csharp
public bool IsValueNull(string attributeName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| attributeName | String | Namnet på attributet. |

### Returvärde

`true` om attributvärdet är `null`; annars `false`.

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


