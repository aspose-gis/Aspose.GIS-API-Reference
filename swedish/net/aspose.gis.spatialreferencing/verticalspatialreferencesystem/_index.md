---
title: "Klass VerticalSpatialReferenceSystem"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem‑klass. Vertikalt SRS är ett endimensionellt SRS som beskriver höjdkordinater."
type: docs
weight: 4760
url: /sv/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Vertikal SRS är ett endimensionellt SRS som beskriver höjdkordinater.

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Returnerar detta SRS konverterat till [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Använd [`IsCompound`](../spatialreferencesystem/iscompound/) för att ta reda på om konvertering är möjlig. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Returnerar detta SRS konverterat till [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Returnerar detta SRS konverterat till [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Returnerar detta SRS konverterat till [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Returnerar detta SRS konverterat till [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | Returnerar detta SRS. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | Returnerar 1, eftersom vertikalt SRS alltid är endimensionellt. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | Kastar InvalidOperationException, eftersom Vertikalt SRS inte har geografiskt datum. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | Returnerar `false`, eftersom Vertikalt SRS inte har geografiskt datum. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | Returnerar `false`, eftersom Vertikalt SRS inte har någon nollmeridian. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Returnerar om detta SRS är sammansatt (en förening av två SRS). Följande kombinationer av SRS i ett sammansatt SRS anses vara giltiga: Geographic SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Geographic. Projected SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Projected. Om kombinationen av SRS:er skiljer sig, blir typen av det sammansatta SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Returnerar om detta SRS är enkelt (inte en förening av två SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Samma som [`Validate`](../spatialreferencesystem/validate/), men returnerar inte felmeddelande. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | Kastar InvalidOperationException, eftersom Vertikalt SRS inte har någon nollmeridian. |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Returnera Vertical. |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | Datum som används i detta SRS. |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | Enhet som används i detta SRS. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Returnerar representation av detta SRS som en WKT-sträng. Resultat‑WKT‑strängen kommer att följa OGC 01-009-specifikationen, vanligtvis benämnd "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | Hämta [`Axis`](../axis/) som beskriver dimensionen. |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | Hämta [`Unit`](../unit/) för dimensionen. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detekterar om detta SRS är ekvivalent med ett annat SRS. . |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | Bestäm om detta SRS är giltigt. Se [`Validate`](../spatialreferencesystem/validate/) för beskrivning av giltighet. |

### Se även

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


