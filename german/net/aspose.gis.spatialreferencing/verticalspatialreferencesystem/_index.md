---
title: "Klasse VerticalSpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem Klasse. Vertikales SRS ist ein eindimensionales SRS, das Höhenkoordinaten beschreibt."
type: docs
weight: 4760
url: /de/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Vertikales SRS ist ein eindimensionales SRS, das Höhenkoordinaten beschreibt.

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Gibt dieses SRS konvertiert zu [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) zurück. Verwenden Sie [`IsCompound`](../spatialreferencesystem/iscompound/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Gibt dieses SRS konvertiert zu [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Gibt dieses SRS konvertiert zu [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Gibt dieses SRS konvertiert zu [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Gibt dieses SRS konvertiert zu [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | Gibt dieses SRS zurück. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | Gibt 1 zurück, da ein vertikales SRS immer eindimensional ist. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | Wirft InvalidOperationException, da ein vertikales SRS kein geografisches Datum hat. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | Gibt `false` zurück, da ein vertikales SRS kein geografisches Datum hat. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | Gibt `false` zurück, da ein vertikales SRS keinen Nullmeridian hat. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Gibt zurück, ob dieses SRS zusammengesetzt ist (eine Vereinigung von zwei SRS). Die folgenden Kombinationen von SRS in einem zusammengesetzten SRS gelten als gültig: Geographic SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Geographic. Projected SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Projected. Wenn die Kombination der SRS unterschiedlich ist, wird der Typ des zusammengesetzten SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Gibt zurück, ob dieses SRS einfach ist (keine Vereinigung von zwei SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Wie [`Validate`](../spatialreferencesystem/validate/), gibt jedoch keine Fehlermeldung zurück. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | Wirft InvalidOperationException, da ein vertikales SRS keinen Nullmeridian hat. |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Gibt Vertical zurück. |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | Datum, das in diesem SRS verwendet wird. |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | Einheit, die in diesem SRS verwendet wird. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Gibt die Darstellung dieses SRS als WKT‑String zurück. Der resultierende WKT‑String entspricht der OGC‑01‑009‑Spezifikation, üblicherweise "WKT1" genannt. |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | Liefert [`Axis`](../axis/), das die Dimension beschreibt. |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | Liefert [`Unit`](../unit/) der Dimension. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Ermittelt, ob dieses SRS einem anderen SRS entspricht. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | Bestimmen Sie, ob dieses SRS gültig ist. Siehe [`Validate`](../spatialreferencesystem/validate/) für die Gültigkeitsbeschreibung. |

### Siehe auch

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


