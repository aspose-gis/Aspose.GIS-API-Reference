---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Projection methode. Haalt parameter met opgegeven naam van deze projectie op. Als er geen dergelijke parameter bestaat, retourneert null"
type: docs
weight: 60
url: /nl/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Haalt parameter met opgegeven naam van deze projectie op. Als er geen dergelijke parameter bestaat - retourneert `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van parameter. |
| type | ParameterType | Type van parameter. Definieert een eenheidsfactor die wordt verwijderd: als type Linear is, dan wordt [`LinearParametersUnit`](../linearparametersunit/) verwijderd en zal het resultaat in meters zijn. als type Angular is, dan wordt [`AngularParametersUnit`](../angularparametersunit/) verwijderd en zal het resultaat in radialen zijn. als type Other is, wordt de parameterwaarde 'as is' geretourneerd. |

### Retourwaarde

Parameter met opgegeven naam of `null` als deze niet aanwezig is.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is null. |

### Zie ook

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


