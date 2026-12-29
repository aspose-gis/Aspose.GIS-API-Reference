---
title: "Klasse SpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem class. Das räumliche Referenzsystem ordnet Koordinaten Orten auf der Erde zu. Es gibt verschiedene Arten von SRS, siehe Type. Außerdem, wenn der Typ von SRS geografisch oder projiziert ist, kann SRS zusammengesetzt oder einfach sein, siehe IsCompound."
type: docs
weight: 4700
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Das räumliche Referenzsystem ordnet Koordinaten Orten auf der Erde zu. Es gibt verschiedene Arten von SRS, siehe [`Type`](./type/). Außerdem kann, wenn der Typ von SRS geografisch oder projiziert ist, das SRS zusammengesetzt oder einfach sein, siehe [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Verwenden Sie [`IsCompound`](./iscompound/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Verwenden Sie [`Type`](./type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Verwenden Sie [`Type`](./type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Verwenden Sie [`Type`](./type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Verwenden Sie [`Type`](./type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Verwenden Sie [`Type`](./type/), um herauszufinden, ob die Konvertierung möglich ist. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Gibt die Anzahl der Dimensionen dieses SRS zurück. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Gibt das geografische Datum dieses SRS zurück. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Bestimmt, ob dieses SRS ein geografisches Datum hat. Dies ist für jedes geografische, projizierte und geozentrische SRS wahr. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Gibt zurück, ob dieses SRS einen Nullmeridian hat. Dies ist für jedes geografische, projizierte und geozentrische SRS wahr. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Gibt zurück, ob dieses SRS zusammengesetzt ist (eine Vereinigung von zwei SRS). Die folgenden Kombinationen von SRS in einem zusammengesetzten SRS gelten als gültig: Geographic SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Geographic. Projected SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Projected. Wenn die Kombination der SRS unterschiedlich ist, wird der Typ des zusammengesetzten SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Gibt zurück, ob dieses SRS einfach ist (keine Vereinigung von zwei SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Dasselbe wie [`Validate`](./validate/), aber es wird keine Fehlermeldung zurückgegeben. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Gibt den Prime-Meridian dieses SRS zurück. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Ermittelt den Typ dieses SRS, siehe [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) räumliches Referenzsystem. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimutal Equal Area (EPSG:3035) räumliches Referenzsystem. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Conformal Conic (EPSG:3034) räumliches Referenzsystem. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) räumliches Referenzsystem. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) räumliches Referenzsystem. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / British National Grid (EPSG:27700) räumliches Referenzsystem. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) räumliches Referenzsystem. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) räumliches Referenzsystem. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) räumliches Referenzsystem. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Erstellt ein räumliches Referenzsystem basierend auf dem angegebenen EPSG-Code. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Erstellt ein neues `SpatialReferenceSystem` basierend auf einem WKT (Well‑Known Text)-String. |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Gibt die Darstellung dieses SRS als WKT‑String zurück. Der resultierende WKT‑String entspricht der OGC‑01‑009‑Spezifikation, üblicherweise "WKT1" genannt. |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Liefert [`Axis`](../axis/), das die Dimension beschreibt. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Liefert [`Unit`](../unit/) der Dimension. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Ermittelt, ob dieses SRS einem anderen SRS entspricht. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bestimmen Sie, ob dieses SRS gültig ist. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Erstellt ein zusammengesetztes SRS. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Erstellt ein geozentrisches SRS aus benutzerdefinierten Parametern. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Erstellt ein geografisches SRS aus benutzerdefinierten Parametern. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Erstellt ein lokales Spatial Reference System. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Erstellt ein projiziertes SRS aus benutzerdefinierten Parametern. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Erstellt ein vertikales SRS. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | Bestimmt, ob zwei SRS äquivalent sind. Gleiche Koordinaten äquivalenter SRS entsprechen derselben Stelle auf der Erde. Einige Parameter äquivalenter SRS können unterschiedlich sein, zum Beispiel [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Erstellt ein räumliches Referenzsystem basierend auf dem angegebenen EPSG-Code. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Erstellt ein neues `SpatialReferenceSystem` basierend auf einem WKT (Well‑Known Text)-String. |

### Siehe auch

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


