---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FeatureAttribute-eigenschap. Haalt een waarde op of stelt deze in voor het attribuut die ontbrekende gegevens aangeeft"
type: docs
weight: 50
url: /nl/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Haalt op of stelt een waarde voor het attribuut in, die ontbrekende gegevens aangeeft.

```csharp
public object DefaultValue { get; set; }
```

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException | Het attribuut is vergrendeld. |
| InvalidOperationException | Het attribuut staat geen `null`-waarden toe. |

## Opmerkingen

Dit is de waarde die een ontbrekend stukje informatie vertegenwoordigt, wanneer een attribuut de `null`-waarde niet toestaat. Voor attributen die wel `null`-waarden toestaan ([`CanBeNull`](../canbenull/) == `true`), is `DefaultValue` `null` tenzij expliciet gewijzigd.

### Zie ook

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


