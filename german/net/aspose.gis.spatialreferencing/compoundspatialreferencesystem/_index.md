---
title: "Klasse CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem Klasse. Das zusammengesetzte SRS vereint zwei zugrunde liegende SRS, von denen keines zusammengesetzt sein kann."
type: docs
weight: 4510
url: /de/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

Ein zusammengesetztes SRS vereint zwei zugrunde liegende SRS, von denen keines zusammengesetzt sein kann.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Gib dies zurück. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Gibt dieses SRS konvertiert zu [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Gibt die geografische Darstellung dieses SRS zurück. Wenn dieses zusammengesetzte SRS tatsächlich ein geografisches SRS darstellt, ist das Ergebnis ein dreidimensionales geografisches SRS (mit Längen-, Breitengrad- und Höhen-Dimensionen). Andernfalls wird eine Ausnahme ausgelöst. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Gibt dieses SRS konvertiert zu [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Gibt die projizierte Darstellung dieses SRS zurück. Wenn dieses zusammengesetzte SRS tatsächlich ein projiziertes SRS darstellt, ist das Ergebnis ein dreidimensionales projiziertes SRS (mit X-, Y- und Höhen-Dimensionen). Andernfalls wird eine Ausnahme ausgelöst. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Anzahl der Dimensionen. Für ein zusammengesetztes SRS ist dies die Summe der Dimensionen der zugrunde liegenden SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Gibt das geografische Datum dieses SRS zurück. Wenn sowohl [`Head`](./head/) als auch [`Tail`](./tail/) ein geografisches Datum besitzen, wird das geografische Datum des Head zurückgegeben. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Ein zusammengesetztes SRS hat ein geografisches Datum, wenn eines der zugrunde liegenden SRS ein geografisches Datum hat. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Ein zusammengesetztes SRS hat einen Nullmeridian, wenn eines der zugrunde liegenden SRS einen Nullmeridian hat. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | Erstes zugrunde liegendes SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | Gibt `true` zurück. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Gibt zurück, ob dieses SRS einfach ist (keine Vereinigung von zwei SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Wie [`Validate`](../spatialreferencesystem/validate/), gibt jedoch keine Fehlermeldung zurück. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Gibt den Nullmeridian dieses SRS zurück. Wenn sowohl [`Head`](./head/) als auch [`Tail`](./tail/) einen Nullmeridian besitzen, wird der Nullmeridian des Head zurückgegeben. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | Zweites zugrunde liegendes SRS. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Typ dieses zusammengesetzten SRS. Kann Geographic sein, wenn dieses zusammengesetzte SRS eine Kombination aus geografischem und vertikalem SRS ist, oder Projected, wenn dieses zusammengesetzte SRS eine Kombination aus projiziertem und vertikalem SRS ist. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Gibt die Darstellung dieses SRS als WKT‑String zurück. Der resultierende WKT‑String entspricht der OGC‑01‑009‑Spezifikation, üblicherweise "WKT1" genannt. |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Liefert [`Axis`](../axis/), das die Dimension beschreibt. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Liefert [`Unit`](../unit/) der Dimension. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Ermittelt, ob dieses SRS einem anderen SRS entspricht. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Bestimmen Sie, ob dieses SRS gültig ist. Siehe [`Validate`](../spatialreferencesystem/validate/) für die Gültigkeitsbeschreibung. |

### Siehe auch

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


