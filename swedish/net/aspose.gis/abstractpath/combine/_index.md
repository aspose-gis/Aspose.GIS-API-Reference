---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS för .NET API-referens"
description: "AbstractPath-metod. Kombinerar detta AbstractPath med angivna sökvägskomponenter."
type: docs
weight: 50
url: /sv/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Kombinerar detta [`AbstractPath`](../) med angivna sökvägskomponenter.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| location | String | En sökvägskomponent att lägga till detta [`AbstractPath`](../). |

### Returvärde

Ett nytt [`AbstractPath`](../) som pekar på en [`Location`](../location/) som är en kombination av platserna för detta [`AbstractPath`](../) och argumentet.

## Anmärkningar

Vanligtvis bör denna metod inte åsidosättas av en ärvande klass. Standardimplementeringen konkatenerar denna [`Location`](../location/) med argumentet och anropar [`WithLocation`](../withlocation/)-metoden med den konkatenerade strängen som argument. Kombinationsresultatet definieras på följande sätt: Om argumentet börjar med [`Separator`](../separator/), är kombinationsresultatet lika med argumentet; Annars, om [`Location`](../location/) slutar med [`Separator`](../separator/), är kombinationsresultatet lika med ` + `; Annars är resultatet lika med ` + + `

### Se även

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


