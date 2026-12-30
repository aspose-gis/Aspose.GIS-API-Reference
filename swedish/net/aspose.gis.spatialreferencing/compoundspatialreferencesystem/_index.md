---
title: "Klass CompoundSpatialReferenceSystem"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem-klass. Sammanställt SRS förenar två underliggande SRS, varav ingen kan vara sammansatt."
type: docs
weight: 4510
url: /sv/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

Sammansatt SRS förenar två underliggande SRS, där ingen av dem kan vara sammansatt.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Returnera detta. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Returnerar detta SRS konverterat till [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Returnera geografisk representation av detta SRS. Om detta sammansatta SRS faktiskt representerar ett geografiskt SRS blir resultatet ett tredimensionellt geografiskt SRS (med longitud-, latitud- och höjddimensioner). Annars kastas ett undantag. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Returnerar detta SRS konverterat till [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Returnera projicerad representation av detta SRS. Om detta sammansatta SRS faktiskt representerar ett projicerat SRS blir resultatet ett tredimensionellt projicerat SRS (med X-, Y- och höjddimensioner). Annars kastas ett undantag. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Returnerar detta SRS konverterat till [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Använd [`Type`](../spatialreferencesystem/type/) för att ta reda på om konvertering är möjlig. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Antal dimensioner. För ett sammansatt SRS är detta summan av antalet dimensioner i de underliggande SRS:erna. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Returnera geografisk datum för detta SRS. Om både [`Head`](./head/) och [`Tail`](./tail/) har geografisk datum – returnera den geografiska datumet för huvudet. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Sammansatt SRS har geografisk datum om någon av de underliggande SRS:erna har geografisk datum. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Sammansatt SRS har primärmeridian om någon av de underliggande SRS:erna har primärmeridian. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | Första underliggande SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | Returnerar `true`. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Returnerar om detta SRS är enkelt (inte en förening av två SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Samma som [`Validate`](../spatialreferencesystem/validate/), men returnerar inte felmeddelande. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Returnera primärmeridian för detta SRS. Om både [`Head`](./head/) och [`Tail`](./tail/) har primärmeridian – returnera primärmeridianen för huvudet. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | Andra underliggande SRS. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Typ av detta sammansatta SRS. Kan vara Geographic om detta sammansatta SRS är en kombination av geografiskt och vertikalt SRS, eller Projected om det är en kombination av projicerat och vertikalt SRS. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Returnerar representation av detta SRS som en WKT-sträng. Resultat‑WKT‑strängen kommer att följa OGC 01-009-specifikationen, vanligtvis benämnd "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Hämta [`Axis`](../axis/) som beskriver dimensionen. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Hämta [`Unit`](../unit/) för dimensionen. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detekterar om detta SRS är ekvivalent med ett annat SRS. . |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Bestäm om detta SRS är giltigt. Se [`Validate`](../spatialreferencesystem/validate/) för beskrivning av giltighet. |

### Se även

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


