---
title: "Klasse Ellipsoid"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.Ellipsoid Klasse. Ein Ellipsoid stellt ein Ellipsoid dar, das die Erde annähert."
type: docs
weight: 4520
url: /de/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Ein Ellipsoid stellt ein Ellipsoid dar, das die Erde annähert.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Erstellt ein neues Ellipsoid. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Airy-Ellipsoid. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | GRS 1980 Ellipsoid. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | WGS 72 Ellipsoid. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | WGS 84 Ellipsoid. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Inverse Abflachung des Ellipsoids. 0, wenn dies eine Kugel ist. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Erkennt, ob dieses Ellipsoid eine Kugel ist. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Erkennt, ob das Ellipsoid gültig ist: seine Halbachse ist größer als 0 und die inverse Abflachung ist positiv oder gleich 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Halbachse des Ellipsoids. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Kleinhalbachse des Ellipsoids. Gleich der Halbachse, wenn dies eine Kugel ist. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Bestimmt, ob zwei Ellipsoide äquivalent sind. Wenn Ellipsoid A äquivalent zu Ellipsoid B ist, haben sie dieselbe Halbachse und inverse Abflachung. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Bestimmt, ob zwei Ellipsoide äquivalent sind. Wenn Ellipsoid A äquivalent zu Ellipsoid B ist, haben sie dieselbe Halbachse und inverse Abflachung. |

### Siehe auch

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


