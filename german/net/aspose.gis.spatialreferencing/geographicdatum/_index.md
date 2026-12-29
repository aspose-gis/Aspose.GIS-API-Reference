---
title: "Klasse GeographicDatum"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.GeographicDatum Klasse. Das geografische Datum verknüpft Längen- und Breitengrad mit einem bestimmten Ort auf der Erde"
type: docs
weight: 4570
url: /de/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Ein geographisches Datum verknüpft Längen- und Breitengrad mit einem bestimmten Ort auf der Erde.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Erstellt eine neue Instanz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | ETRS 89 Datum. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | NAD 83 Datum. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | OSGB 1936 Datum. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | WGS 72 Datum. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | WGS 84 Datum. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Ellipsoid, das in diesem Datum verwendet wird, um die Erde zu approximieren. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters, die verwendet werden können, um Koordinaten in diesem Datum in Koordinaten des WGS84-Datums zu transformieren. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | Bestimmt, ob zwei Datums äquivalent sind. Gleiche Koordinaten äquivalenter Datums entsprechen demselben Ort auf der Erde. Einige Parameter äquivalenter Datums können unterschiedlich sein, zum Beispiel [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | Bestimmt, ob zwei Datums äquivalent sind. Gleiche Koordinaten äquivalenter Datums entsprechen demselben Ort auf der Erde. Einige Parameter äquivalenter Datums können unterschiedlich sein, zum Beispiel [`Name`](../identifiableobject/name/). |

### Siehe auch

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


