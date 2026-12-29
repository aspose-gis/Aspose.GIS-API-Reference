---
title: "Klasse ProjectedSpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem class. Projected SRS ist das Ergebnis der Anwendung einer Projektion auf ein geografisches SRS. Ein projiziertes SRS kann zweidimensional oder dreidimensional sein. Wenn das projizierte SRS dreidimensional ist, dann ist es tatsächlich ein zusammengesetztes SRS aus einem zweidimensionalen projizierten SRS und einem eindimensionalen vertikalen SRS."
type: docs
weight: 4670
url: /de/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Ein projiziertes SRS ist das Ergebnis der Anwendung einer Projektion auf ein geographisches SRS. Ein projiziertes SRS kann zweidimensional oder dreidimensional sein. Wenn ein projiziertes SRS dreidimensional ist, dann ist es tatsächlich ein zusammengesetztes SRS aus einem zweidimensionalen projizierten SRS und einem eindimensionalen vertikalen SRS.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Einheit, die für Winkelwerte in diesem SRS und für Winkelparameter von [`Projection`](./projection/) verwendet wird. Entspricht der Winkeleinheit von [`Base`](./base/). |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Gibt dieses SRS konvertiert zu [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/) zurück. Verwenden Sie [`IsCompound`](../spatialreferencesystem/iscompound/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Gibt dieses SRS konvertiert zu [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Gibt dieses SRS konvertiert zu [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Gibt dieses SRS konvertiert zu [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) zurück. Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Gib dies zurück. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Gibt dieses SRS zurück, konvertiert zu [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Verwenden Sie [`Type`](../spatialreferencesystem/type/), um herauszufinden, ob die Konvertierung möglich ist. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Reihenfolge der Achsen in diesem SRS. Wenn dieses SRS nicht gültig ist und falsche Achsenrichtungen hat, wird Invalid zurückgegeben. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | Geografisches SRS, auf das [`Projection`](./projection/) angewendet wurde, um dieses SRS zu erhalten. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Gibt die Anzahl der Dimensionen in diesem SRS zurück. Für ein projiziertes SRS kann dies sein: zwei – wenn es ein einzelnes projiziertes SRS ist. drei – wenn es ein zusammengesetztes SRS ist, das aus einem einzelnen, zweidimensionalen projizierten SRS und einem vertikalen SRS besteht, das die dritte Dimension hinzufügt. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Wenn der Bezeichner dieses Objekts ein EPSG‑Bezeichner ist, wird sein Code zurückgegeben. Andernfalls wird -1 zurückgegeben. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Gibt das geografische Datum dieses SRS zurück. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Gibt true zurück, da projizierte SRS immer einen Prime-Meridian haben. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Gibt true zurück, da projizierte SRS immer einen Prime-Meridian haben. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Bezeichner dieses identifizierbaren Objekts. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Gibt zurück, ob dieses SRS zusammengesetzt ist (eine Vereinigung von zwei SRS). Die folgenden Kombinationen von SRS in einem zusammengesetzten SRS gelten als gültig: Geographic SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Geographic. Projected SRS + Vertical SRS, in diesem Fall ist der Typ des zusammengesetzten SRS Projected. Wenn die Kombination der SRS unterschiedlich ist, wird der Typ des zusammengesetzten SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Gibt zurück, ob dieses SRS einfach ist (keine Vereinigung von zwei SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Wie [`Validate`](../spatialreferencesystem/validate/), gibt jedoch keine Fehlermeldung zurück. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Einheit, die für lineare Dimensionen in diesem SRS und für lineare Parameter von [`Projection`](./projection/) verwendet wird. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Name dieses Objekts. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Gibt den Prime-Meridian dieses SRS zurück. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Projektion, die auf [`Base`](./base/) angewendet wurde, um dieses SRS zu erhalten. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Gibt Projected zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Gibt die Darstellung dieses SRS als WKT‑String zurück. Der resultierende WKT‑String entspricht der OGC‑01‑009‑Spezifikation, üblicherweise "WKT1" genannt. |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Liefert [`Axis`](../axis/), das die Dimension beschreibt. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Liefert [`Unit`](../unit/) der Dimension. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Ermittelt, ob dieses SRS einem anderen SRS entspricht. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bestimmen Sie, ob dieses SRS gültig ist. |

### Siehe auch

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


