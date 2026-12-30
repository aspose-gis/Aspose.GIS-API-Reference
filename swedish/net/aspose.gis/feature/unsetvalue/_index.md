---
title: "Feature.UnsetValue"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Tar bort attributvärdet från denna feature"
type: docs
weight: 130
url: /sv/net/aspose.gis/feature/unsetvalue/
---
## Feature.UnsetValue method

Tar bort attributvärdet från detta objekt.

```csharp
public void UnsetValue(string attributeName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| attributeName | String | Namnet på attributet. |

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Attributet är inte låst. |
| InvalidOperationException | Värdet för detta attribut kan inte tas bort. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| ArgumentNullException | Attributnamnet är `null`. |

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


