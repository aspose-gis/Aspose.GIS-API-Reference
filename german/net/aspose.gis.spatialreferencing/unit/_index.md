---
title: "Klasse Unit"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.Unit class. Stellt die Maßeinheit dar"
type: docs
weight: 4740
url: /de/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Stellt die Maßeinheit dar.

```csharp
public class Unit : IdentifiableObject
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Neue Instanz erstellen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Erhalte die Einheit, die Grad darstellt. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Erhalte die Einheit, die Meter darstellt. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Erhalte die Einheit, die Radianten darstellt. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Faktor zu Meter, wenn dies eine Längeneinheit ist, Faktor zu Radiant, wenn dies eine Winkeleinheit ist. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Konvertiert das Argument in die Einheit, die durch diese Instanz beschrieben wird. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Konvertiert das Argument von der Einheit, die durch diese Instanz beschrieben wird, zu Radianten oder Metern. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |

### Siehe auch

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


