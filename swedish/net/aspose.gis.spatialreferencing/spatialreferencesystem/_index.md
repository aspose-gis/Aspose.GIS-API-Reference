---
title: "Klass SpatialReferenceSystem"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem-klass. Spatialt referenssystem kartlägger koordinater till platser på jorden. Det finns olika typer av SRS, se Type. Dessutom, om typen av SRS är Geographic eller Projected, kan SRS vara sammansatt eller enkel, se IsCompound"
type: docs
weight: 4700
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Spatialt referenssystem kartlägger koordinater till platser på jorden. Det finns olika typer av SRS, se [`Type`](./type/). Dessutom, om typen av SRS är Geographic eller Projected, kan SRS vara sammansatt eller enkel, se [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Returnerar detta SRS konverterat till [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Använd [`IsCompound`](./iscompound/) för att ta reda på om konvertering är möjlig. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Returnerar detta SRS konverterat till [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Använd [`Type`](./type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Returnerar detta SRS konverterat till [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Använd [`Type`](./type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Returnerar detta SRS konverterat till [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Använd [`Type`](./type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Returnerar detta SRS konverterat till [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Använd [`Type`](./type/) för att ta reda på om konvertering är möjlig. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Returnerar detta SRS konverterat till [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Använd [`Type`](./type/) för att ta reda på om konvertering är möjlig. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Returnerar antalet dimensioner i detta SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Om detta objekts identifierare är en EPSG-identifierare - returnera dess kod. Annars - returnera -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Returnerar geografisk datum för detta SRS. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Bestämmer om detta SRS har geografisk datum. Detta är sant för varje geografisk, projicerad och geocentrisk SRS. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Returnerar om detta SRS har primärmeridian. Detta är sant för varje geografisk, projicerad och geocentrisk SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifierare för detta identifierbara objekt. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Returnerar om detta SRS är sammansatt (en förening av två SRS). Följande kombinationer av SRS i ett sammansatt SRS anses vara giltiga: Geographic SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Geographic. Projected SRS + Vertical SRS, i så fall blir typen av det sammansatta SRS Projected. Om kombinationen av SRS:er skiljer sig, blir typen av det sammansatta SRS Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Returnerar om detta SRS är enkelt (inte en förening av två SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Samma som [`Validate`](./validate/), men returnerar inte felmeddelande. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Namn på detta objekt. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Returnerar primärmeridianen för detta SRS. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Hämtar typ av detta SRS, se [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) rumligt referenssystem. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimutal Likarea (EPSG:3035) rumligt referenssystem. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Konform Konisk (EPSG:3034) rumligt referenssystem. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) rumligt referenssystem. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) rumligt referenssystem. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / Brittisk Nationell Rutnät (EPSG:27700) rumligt referenssystem. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) rumligt referenssystem. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) rumligt referenssystem. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) rumligt referenssystem. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Skapa ett rumligt referenssystem baserat på den angivna EPSG-koden. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Skapar ett nytt `SpatialReferenceSystem` baserat på en WKT (Well-Known Text)-sträng. |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Returnerar representation av detta SRS som en WKT-sträng. Resultat‑WKT‑strängen kommer att följa OGC 01-009-specifikationen, vanligtvis benämnd "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Hämta [`Axis`](../axis/) som beskriver dimensionen. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Hämta [`Unit`](../unit/) för dimensionen. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detekterar om detta SRS är ekvivalent med ett annat SRS. . |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bestäm om detta SRS är giltigt. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Skapa sammansatt SRS. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Skapa geocentrisk SRS från anpassade parametrar. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Skapa geografisk SRS från anpassade parametrar. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Skapa lokalt Spatial Reference System. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Skapa projicerad SRS från anpassade parametrar. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Skapa vertikal SRS. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | Bestämmer om två SRS är ekvivalenta. Samma koordinater för ekvivalenta SRS motsvarar samma plats på jorden. Vissa parametrar för ekvivalenta SRS kan vara olika, till exempel [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Skapa ett rumligt referenssystem baserat på den angivna EPSG-koden. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Skapar ett nytt `SpatialReferenceSystem` baserat på en WKT (Well-Known Text)-sträng. |

### Se även

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


