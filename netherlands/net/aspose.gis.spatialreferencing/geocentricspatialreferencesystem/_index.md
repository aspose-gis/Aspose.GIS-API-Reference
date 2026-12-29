---
title: "Klasse GeocentricSpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem klasse. Geocentrisch SRS is een 3-dimensionaal cartesiaans SRS met oorsprong in het middelpunt van de aarde"
type: docs
weight: 4540
url: /nl/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

Geocentrische SRS is een 3‑dimensionaal cartesiaans SRS met oorsprong in het middelpunt van de aarde.

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Retourneert dit SRS geconverteerd naar [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gebruik [`IsCompound`](../spatialreferencesystem/iscompound/) om te achterhalen of conversie mogelijk is. |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | Retourneer dit. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Retourneert dit SRS geconverteerd naar [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Retourneert dit SRS geconverteerd naar [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Retourneert dit SRS geconverteerd naar [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Retourneert dit SRS geconverteerd naar [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | Volgorde van assen in dit SRS. Als dit SRS niet geldig is en verkeerde asrichtingen heeft, wordt Invalid geretourneerd. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | Retourneer 3, aangezien een geocentrisch SRS altijd drie-dimensionaal is. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | Retourneer de geografische datum van dit SRS. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | Retourneer `true`, aangezien een geocentrisch SRS altijd een geografische datum heeft. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | Retourneer `true`, aangezien een geocentrisch SRS altijd een nulmeridiaan heeft. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Retourneert of dit SRS samengesteld is (een vereniging van twee SRS). De volgende combinaties van SRS in een samengesteld SRS worden als geldig beschouwd: Geographic SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Geographic zijn. Projected SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Projected zijn. Als de combinatie van SRS's verschilt, zal het type van het samengestelde SRS Unknown zijn. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Retourneert of dit SRS enkelvoudig is (geen vereniging van twee SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Hetzelfde als [`Validate`](../spatialreferencesystem/validate/), maar retourneer geen foutmelding. |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | Eenheid, gebruikt in dit SRS. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | Retourneer de nulmeridiaan van dit SRS. |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Retourneer Geocentric. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Retourneert de representatie van dit SRS als WKT-string. De resulterende WKT-string zal overeenkomen met de OGC 01-009-specificatie, meestal genaamd "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | Haal [`Axis`](../axis/) op die de dimensie beschrijft. |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | Haal [`Unit`](../unit/) van de dimensie op. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detecteert of dit SRS equivalent is aan een ander SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | Bepaal of dit SRS geldig is. Zie [`Validate`](../spatialreferencesystem/validate/) voor de beschrijving van de geldigheid. |

### Zie ook

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


