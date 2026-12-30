---
title: "Feature.CopyValues"
second_title: "Aspose.GIS för .NET API-referens"
description: "Feature-metod. Kopierar värden för attribut från en annan feature"
type: docs
weight: 20
url: /sv/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Kopierar attributvärden från ett annat objekt.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| inputFeature | Feature | Funktionen att kopiera värden från. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | Attributet med detta namn finns inte i detta lager. |
| InvalidOperationException | Attributet är inte låst. |
| InvalidOperationException | Inmatningsvärdet är `null` och attributet i denna feature får inte vara `null`. |
| [GisException](../../gisexception/) | Ett attribut har samma namn men olika datatyper i funktionerna. |

## Anmärkningar

Denna metod kopierar endast attribut med matchande namn.

### Se även

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


