---
title: "Klasse Unit"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.Unit klasse. Vertegenwoordigt meeteenheid"
type: docs
weight: 4740
url: /nl/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Stelt meeteenheid voor.

```csharp
public class Unit : IdentifiableObject
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Maak een nieuw exemplaar. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Haal Unit op die graden vertegenwoordigt. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Haal Unit op die meters vertegenwoordigt. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Haal Unit op die radialen vertegenwoordigt. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Factor naar meter, als dit een lengteenheid is, factor naar radian, als dit een hoekeenheid is. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Converteert argument naar unit, beschreven door deze instantie. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Converteert argument van unit, beschreven door deze instantie, naar radialen of meters. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |

### Zie ook

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


