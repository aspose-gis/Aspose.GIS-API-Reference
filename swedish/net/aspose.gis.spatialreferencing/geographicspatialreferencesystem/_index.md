---
title: "Klass GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. Ett geografiskt SRS är ett SRS som är baserat på longitud och latitud. Ett geografiskt SRS kan vara tvådimensionellt eller tredimensionellt. Om ett geografiskt SRS är tredimensionellt är det faktiskt ett sammansatt SRS av ett tvådimensionellt SRS och ett vertikalt SRS"
type: docs
weight: 4580
url: /sv/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Ett geografiskt SRS är ett SRS som är baserat på longitud och latitud. Ett geografiskt SRS kan vara tvådimensionellt eller tredimensionellt. Om ett geografiskt SRS är tredimensionellt är det i själva verket ett sammansatt SRS bestående av ett tvådimensionellt SRS och ett vertikalt SRS.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Enhet, används för vinkeldimensioner, i detta SRS. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Returnerar detta SRS konverterat till [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Använd [`IsCompound`](../spatialreferencesystem/iscompound/) för att ta reda på om konvertering är möjlig. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Returnerar detta SRS konverterat till [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Returnerar detta. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Returnerar detta SRS konverterat till [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Returnerar detta SRS konverterat till [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Returnerar detta SRS konverterat till [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Ordning av axlar i detta SRS. Om detta SRS inte är giltigt och har felaktiga axelriktningar, returneras Invalid. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Returnerar antalet dimensioner i detta SRS. För geografiskt SRS kan detta vara: två - om det är ett enkelt geografiskt SRS. tre - om det är ett sammansatt SRS, som består av ett enkelt, tvådimensionellt, geografiskt SRS och ett vertikalt SRS, vilket lägger till en tredje dimension. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Returnerar geografisk datum för detta SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Returnerar `true`, eftersom geografiskt SRS alltid har en primär meridian. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Returnerar `true`, eftersom geografiskt SRS alltid har en primär meridian. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Returnerar om detta SRS är sammansatt (en förening av två SRS). Följande kombinationer av SRS i ett sammansatt SRS anses vara giltiga: Geographic SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Geographic. Projected SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Projected. Om kombinationen av SRS:er skiljer sig, blir typen av det sammansatta SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Returnerar om detta SRS är enkelt (inte en förening av två SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Samma som [`Validate`](../spatialreferencesystem/validate/), men returnerar inte felmeddelande. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Returnerar primärmeridianen för detta SRS. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Returnerar Geographic. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Returnerar representation av detta SRS som en WKT-sträng. Resultat‑WKT‑strängen kommer att följa OGC 01-009-specifikationen, vanligtvis benämnd "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Hämta [`Axis`](../axis/) som beskriver dimensionen. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Hämta [`Unit`](../unit/) för dimensionen. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detekterar om detta SRS är ekvivalent med ett annat SRS. . |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bestäm om detta SRS är giltigt. |

### Se även

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


