---
title: "Klasse SpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystem klasse. Een ruimtelijk referentiesysteem brengt coördinaten in kaart op plaatsen op aarde. Er zijn verschillende typen SRS, zie Type. Bovendien, als het type SRS Geografisch of Geprojecteerd is, kan een SRS samengesteld of enkel zijn, zie IsCompound"
type: docs
weight: 4700
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Een ruimtelijk referentiesysteem brengt coördinaten in kaart op plaatsen op aarde. Er zijn verschillende typen SRS, zie [`Type`](./type/). Bovendien, als het type SRS Geografisch of Geprojecteerd is, kan een SRS samengesteld of enkel zijn, zie [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Retourneert dit SRS geconverteerd naar [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gebruik [`IsCompound`](./iscompound/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Retourneert dit SRS geconverteerd naar [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gebruik [`Type`](./type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Retourneert dit SRS geconverteerd naar [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Gebruik [`Type`](./type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Retourneert dit SRS geconverteerd naar [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gebruik [`Type`](./type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Retourneert dit SRS geconverteerd naar [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Gebruik [`Type`](./type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Retourneert dit SRS geconverteerd naar [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gebruik [`Type`](./type/) om te achterhalen of conversie mogelijk is. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Retourneert het aantal dimensies in dit SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Retourneert het geografische datum van dit SRS. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Bepaalt of dit SRS een geografische datum heeft. Dit is waar voor elk geografisch, geprojecteerd en geocentrisch SRS. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Retourneert of dit SRS een nulmeridiaan heeft. Dit is waar voor elk geografisch, geprojecteerd en geocentrisch SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Retourneert of dit SRS samengesteld is (een vereniging van twee SRS). De volgende combinaties van SRS in een samengesteld SRS worden als geldig beschouwd: Geographic SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Geographic zijn. Projected SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Projected zijn. Als de combinatie van SRS's verschilt, zal het type van het samengestelde SRS Unknown zijn. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Retourneert of dit SRS enkelvoudig is (geen vereniging van twee SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Hetzelfde als [`Validate`](./validate/), maar retourneert geen foutmelding. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Retourneert de primaire meridiaan van dit SRS. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Haalt het type van dit SRS op, zie [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) ruimtelijk referentiesysteem. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimutale Gelijk-oppervlakte (EPSG:3035) ruimtelijk referentiesysteem. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Conformale Kegel (EPSG:3034) ruimtelijk referentiesysteem. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) ruimtelijk referentiesysteem. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) ruimtelijk referentiesysteem. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / Britse Nationale Raster (EPSG:27700) ruimtelijk referentiesysteem. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) ruimtelijk referentiesysteem. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) ruimtelijk referentiesysteem. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) ruimtelijk referentiesysteem. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Maak een ruimtelijk referentiesysteem aan op basis van de opgegeven EPSG-code. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Maakt een nieuw `SpatialReferenceSystem` aan op basis van een WKT (Well-Known Text) tekenreeks. |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Retourneert de representatie van dit SRS als WKT-string. De resulterende WKT-string zal overeenkomen met de OGC 01-009-specificatie, meestal genaamd "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Haal [`Axis`](../axis/) op die de dimensie beschrijft. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Haal [`Unit`](../unit/) van de dimensie op. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detecteert of dit SRS equivalent is aan een ander SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bepaal of dit SRS geldig is. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Maak een samengesteld SRS aan. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Maak een geocentrisch SRS aan op basis van aangepaste parameters. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Maak een geografisch SRS aan op basis van aangepaste parameters. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Maak een lokaal Spatial Reference System aan. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Maak een geprojecteerd SRS aan op basis van aangepaste parameters. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Maak een verticaal SRS aan. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | Bepaalt of twee SRS equivalent zijn. Dezelfde coördinaten van equivalente SRS komen overeen met dezelfde plaats op aarde. Sommige parameters van equivalente SRS kunnen verschillen, bijvoorbeeld [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Maak een ruimtelijk referentiesysteem aan op basis van de opgegeven EPSG-code. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Maakt een nieuw `SpatialReferenceSystem` aan op basis van een WKT (Well-Known Text) tekenreeks. |

### Zie ook

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


