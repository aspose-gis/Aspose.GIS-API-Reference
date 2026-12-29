---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "AbstractPath-methode. Combineert deze AbstractPath met opgegeven padcomponenten"
type: docs
weight: 50
url: /nl/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

Combineert deze [`AbstractPath`](../) met opgegeven padcomponenten.

```csharp
public virtual AbstractPath Combine(string location)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| location | String | Een padcomponent om toe te voegen aan deze [`AbstractPath`](../). |

### Retourwaarde

Een nieuwe [`AbstractPath`](../) die wijst naar een [`Location`](../location/) die een combinatie is van de locaties van deze [`AbstractPath`](../) en het argument.

## Opmerkingen

Meestal mag deze methode niet worden overschreven door een afgeleide klasse. De standaardimplementatie plakt deze [`Location`](../location/) aan het argument en roept de [`WithLocation`](../withlocation/)‑methode aan met de samengevoegde string als argument. Het combinatieresultaat wordt als volgt gedefinieerd: Als het argument begint met de [`Separator`](../separator/), is het combinatieresultaat gelijk aan het argument; Anders, als [`Location`](../location/) eindigt met de [`Separator`](../separator/), is het combinatieresultaat gelijk aan ` + `; Anders is het resultaat gelijk aan ` + + `

### Zie ook

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


