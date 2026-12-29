---
title: "Klasse GeocentricSpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem-Klasse. Geozentrisches SRS ist ein 3‑dimensionales kartesisches SRS mit Ursprung im Erdmittelpunkt."
type: docs
weight: 4540
url: /de/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

Ein geozentrisches SRS ist ein dreidimensionales kartesisches SRS mit Ursprung im Erdmittelpunkt.

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Gibt dieses SRS konvertiert zu [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) zurück. Verwenden Sie [`IsCompound`](../spatialreferencesystem/iscompound/), um herauszufinden, ob die Konvertierung möglich ist. |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | Gib dies zurück. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Gibt dieses SRS konvertiert zu [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Gibt dieses SRS konvertiert zu [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Gibt dieses SRS konvertiert zu [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | Reihenfolge der Achsen in diesem SRS. Wenn dieses SRS nicht gültig ist und falsche Achsenrichtungen hat, wird Invalid zurückgegeben. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | Gibt 3 zurück, da ein geozentrisches SRS immer dreidimensional ist. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | Gibt das geografische Datum dieses SRS zurück. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | Gibt `true` zurück, da ein geozentrisches SRS immer ein geografisches Datum hat. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | Gibt `true` zurück, da ein geozentrisches SRS immer den Nullmeridian hat. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Gibt zurück, ob dieses SRS zusammengesetzt ist (eine Vereinigung von zwei SRS). Die folgenden Kombinationen von SRS in einem zusammengesetzten SRS gelten als gültig: Geographic SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Geographic. Projected SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Projected. Wenn die Kombination der SRS unterschiedlich ist, wird der Typ des zusammengesetzten SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Gibt zurück, ob dieses SRS einfach ist (keine Vereinigung von zwei SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Wie [`Validate`](../spatialreferencesystem/validate/), gibt jedoch keine Fehlermeldung zurück. |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | Einheit, die in diesem SRS verwendet wird. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | Gibt den Nullmeridian dieses SRS zurück. |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Gibt Geocentric zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Gibt die Darstellung dieses SRS als WKT‑String zurück. Der resultierende WKT‑String entspricht der OGC‑01‑009‑Spezifikation, üblicherweise "WKT1" genannt. |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | Liefert [`Axis`](../axis/), das die Dimension beschreibt. |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | Liefert [`Unit`](../unit/) der Dimension. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Ermittelt, ob dieses SRS einem anderen SRS entspricht. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | Bestimmen Sie, ob dieses SRS gültig ist. Siehe [`Validate`](../spatialreferencesystem/validate/) für die Gültigkeitsbeschreibung. |

### Siehe auch

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


