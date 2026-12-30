---
title: "Klass Projection"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.Projection-klass. Representerar en projektionmetod med parametrar som transformerar longitud och latitud till x y"
type: docs
weight: 4690
url: /sv/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Representerar en projektionmetod med parametrar som omvandlar (longitud, latitud) till (x, y).

```csharp
public class Projection : IdentifiableObject
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Enhet som används för vinkulära parametrar. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Enhet som används för linjära parametrar. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Hämtar en uppräkningsbar samling av namn på parametrar som ges till denna projektion |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Hämtar parameter med angivet namn för denna projektion. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Bestämmer om två projektioner är ekvivalenta. Ekvivalenta projektioner avbildar (longitude, latitude) till (x, y) på samma sätt. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Hämtar parameter med angivet namn för denna projektion. Om det inte finns någon sådan parameter returneras `null`. |

### Se även

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


