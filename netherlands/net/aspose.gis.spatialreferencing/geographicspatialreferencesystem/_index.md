---
title: "Klasse GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem klasse. Een Geographic SRS is een SRS die gebaseerd is op lengtegraad en breedtegraad. Een Geographic SRS kan tweedimensionaal of driedimensionaal zijn. Als een geographic SRS driedimensionaal is, dan is het eigenlijk een samengestelde SRS van een tweedimensionale SRS en een verticale SRS"
type: docs
weight: 4580
url: /nl/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Een geografische SRS is een SRS die gebaseerd is op lengte- en breedtegraad. Een geografische SRS kan tweedimensionaal of driedimensionaal zijn. Als een geografische SRS driedimensionaal is, dan is het eigenlijk een samengestelde SRS van een tweedimensionale SRS en een verticale SRS.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Eenheid, gebruikt voor hoeksdimensies, in dit SRS. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Retourneert dit SRS geconverteerd naar [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gebruik [`IsCompound`](../spatialreferencesystem/iscompound/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Retourneert dit SRS geconverteerd naar [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Retourneert dit. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Retourneert dit SRS geconverteerd naar [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Retourneert dit SRS geconverteerd naar [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Retourneert dit SRS geconverteerd naar [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Volgorde van assen in dit SRS. Als dit SRS niet geldig is en verkeerde asrichtingen heeft, wordt Invalid geretourneerd. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Retourneert het aantal dimensies in dit SRS. Voor een geographic SRS kan dit zijn: twee - als dit een enkel geographic SRS is. drie - als dit een samengestelde SRS is, die bestaat uit een enkel, tweedimensionaal, geographic SRS en een verticale SRS, die een derde dimensie toevoegt. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Retourneert het geografische datum van dit SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Retourneert `true`, aangezien een geographic SRS altijd een nulmeridiaan heeft. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Retourneert `true`, aangezien een geographic SRS altijd een nulmeridiaan heeft. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Retourneert of dit SRS samengesteld is (een vereniging van twee SRS). De volgende combinaties van SRS in een samengesteld SRS worden als geldig beschouwd: Geographic SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Geographic zijn. Projected SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Projected zijn. Als de combinatie van SRS's verschilt, zal het type van het samengestelde SRS Unknown zijn. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Retourneert of dit SRS enkelvoudig is (geen vereniging van twee SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Hetzelfde als [`Validate`](../spatialreferencesystem/validate/), maar retourneer geen foutmelding. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Retourneert de primaire meridiaan van dit SRS. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Retourneert Geographic. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Retourneert de representatie van dit SRS als WKT-string. De resulterende WKT-string zal overeenkomen met de OGC 01-009-specificatie, meestal genaamd "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Haal [`Axis`](../axis/) op die de dimensie beschrijft. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Haal [`Unit`](../unit/) van de dimensie op. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detecteert of dit SRS equivalent is aan een ander SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Bepaal of dit SRS geldig is. |

### Zie ook

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


