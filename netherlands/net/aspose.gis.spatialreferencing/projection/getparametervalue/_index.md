---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Projection methode. Haalt parameter met opgegeven naam van deze projectie op"
type: docs
weight: 40
url: /nl/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Haalt parameter met opgegeven naam van deze projectie op.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| naam | String | Naam van parameter. |
| type | ParameterType | Type van parameter. Definieert een eenheidsfactor die wordt verwijderd: als type Linear is, dan wordt [`LinearParametersUnit`](../linearparametersunit/) verwijderd en zal het resultaat in meters zijn. als type Angular is, dan wordt [`AngularParametersUnit`](../angularparametersunit/) verwijderd en zal het resultaat in radialen zijn. als type Other is, wordt de parameterwaarde 'as is' geretourneerd. |

### Retourwaarde

Parameter met opgegeven naam.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is null. |
| InvalidOperationException | Er is geen parameter met deze naam. |

### Zie ook

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


