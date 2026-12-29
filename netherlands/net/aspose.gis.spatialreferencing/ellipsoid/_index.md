---
title: "Klasse Ellipsoid"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid klasse. Ellipsoid stelt een ellipsoïde voor die de aarde benadert."
type: docs
weight: 4520
url: /nl/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Ellipsoïde vertegenwoordigt een ellipsoïde die de aarde benadert.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Maakt een nieuwe Ellipsoid aan. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Airy-ellipsoïde. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | GRS 1980-ellipsoïde. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | WGS 72-ellipsoïde. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | WGS 84-ellipsoïde. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Inverse platheid van de ellipsoïde. 0 als dit een bol is. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Detecteert of deze ellipsoïde een bol is. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Detecteert of de ellipsoïde geldig is: de halve grote as is groter dan 0 en de inverse platheid is positief of gelijk aan 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Halve grote as van de ellipsoïde. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Halve kleine as van de ellipsoïde. Gelijk aan de halve grote as als dit een bol is. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Bepaalt of twee ellipsoïden equivalent zijn. Als ellipsoïde A equivalent is aan ellipsoïde B, dan hebben ze dezelfde halve grote as en inverse platheid. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Bepaalt of twee ellipsoïden equivalent zijn. Als ellipsoïde A equivalent is aan ellipsoïde B, dan hebben ze dezelfde halve grote as en inverse platheid. |

### Zie ook

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


