---
title: "Klasse Projection"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.Projection klasse. Vertegenwoordigt een projectiemethode met parameters die lengte- en breedtegraad transformeren naar x y."
type: docs
weight: 4690
url: /nl/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Stelt een projectiemethode voor met parameters die (lengtegraad, breedtegraad) naar (x, y) transformeert.

```csharp
public class Projection : IdentifiableObject
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Eenheid die wordt gebruikt voor hoekparameters. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Eenheid die wordt gebruikt voor lineaire parameters. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Haalt een doorzoekbare verzameling op van namen van parameters die aan deze projectie zijn gegeven. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Haalt parameter met opgegeven naam van deze projectie op. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Bepaalt of twee projecties equivalent zijn. Equivalente projecties mappen (longitude, latitude) naar (x, y) op dezelfde manier. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Haalt parameter met opgegeven naam van deze projectie op. Als er geen dergelijke parameter bestaat - retourneert `null`. |

### Zie ook

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


