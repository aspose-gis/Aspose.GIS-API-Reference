---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS för .NET API-referens"
description: "Projection metod. Hämtar parameter med angivet namn för denna projektion"
type: docs
weight: 40
url: /sv/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Hämtar parameter med angivet namn för denna projektion.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på parameter. |
| type | ParameterType | Typ av parameter. Definierar enhetsfaktor som kommer att avlägsnas: om typen är Linear så kommer [`LinearParametersUnit`](../linearparametersunit/) att avlägsnas och resultatet blir i meter. om typen är Angular så kommer [`AngularParametersUnit`](../angularparametersunit/) att avlägsnas och resultatet blir i radianer. om typen är Other så returneras parametervärdet 'as is'. |

### Returvärde

Parameter med angivet namn.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är null. |
| InvalidOperationException | Det finns ingen parameter med detta namn. |

### Se även

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


