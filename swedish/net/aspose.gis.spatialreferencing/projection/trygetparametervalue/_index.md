---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS för .NET API-referens"
description: "Projection metod. Hämtar parameter med angivet namn för denna projektion. Om det inte finns någon sådan parameter returneras null"
type: docs
weight: 60
url: /sv/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Hämtar parameter med angivet namn för denna projektion. Om det inte finns någon sådan parameter returneras `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på parameter. |
| type | ParameterType | Typ av parameter. Definierar enhetsfaktor som kommer att avlägsnas: om typen är Linear så kommer [`LinearParametersUnit`](../linearparametersunit/) att avlägsnas och resultatet blir i meter. om typen är Angular så kommer [`AngularParametersUnit`](../angularparametersunit/) att avlägsnas och resultatet blir i radianer. om typen är Other så returneras parametervärdet 'as is'. |

### Returvärde

Parameter med angivet namn eller `null` om den inte finns.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är null. |

### Se även

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


