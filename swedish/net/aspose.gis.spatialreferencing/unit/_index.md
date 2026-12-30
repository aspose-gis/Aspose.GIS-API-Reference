---
title: "Klass Unit"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.Unit class. Representerar mätenhet"
type: docs
weight: 4740
url: /sv/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Representerar mätenhet.

```csharp
public class Unit : IdentifiableObject
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Skapa ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Hämta enhet som representerar grader. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Hämta enhet som representerar meter. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Hämta enhet som representerar radianer. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Faktor till meter, om detta är en längdenhet, faktor till radian, om detta är en vinkelenhet. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Konverterar argument till enhet, beskriven av detta objekt. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Konverterar argument från enhet, beskriven av detta objekt, till radianer eller meter. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |

### Se även

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


