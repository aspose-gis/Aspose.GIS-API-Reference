---
title: "Klasse LocalSpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.LocalSpatialReferenceSystem klasse. Lokale SRS koppelt coördinaten aan een object dat niet de aarde is."
type: docs
weight: 4630
url: /nl/net/aspose.gis.spatialreferencing/localspatialreferencesystem/
---
## LocalSpatialReferenceSystem class

Lokaal SRS gerelateerde coördinaten naar een bepaald object, niet de aarde.

```csharp
public class LocalSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Retourneert dit SRS geconverteerd naar [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gebruik [`IsCompound`](../spatialreferencesystem/iscompound/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Retourneert dit SRS geconverteerd naar [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Retourneert dit SRS geconverteerd naar [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| override [AsLocal](../../aspose.gis.spatialreferencing/localspatialreferencesystem/aslocal/) { get; } | Retourneer dit. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Retourneert dit SRS geconverteerd naar [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Retourneert dit SRS geconverteerd naar [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/localspatialreferencesystem/dimensionscount/) { get; } | Aantal dimensies in deze SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/geographicdatum/) { get; } | Gooit InvalidOperationException, omdat de lokale SRS geen geografisch datum heeft. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasgeographicdatum/) { get; } | Retourneert `false`, omdat de lokale SRS geen geografisch datum heeft. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasprimemeridian/) { get; } | Retourneert `false`, omdat de lokale SRS geen nulmeridiaan heeft. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Retourneert of dit SRS samengesteld is (een vereniging van twee SRS). De volgende combinaties van SRS in een samengesteld SRS worden als geldig beschouwd: Geographic SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Geographic zijn. Projected SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Projected zijn. Als de combinatie van SRS's verschilt, zal het type van het samengestelde SRS Unknown zijn. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Retourneert of dit SRS enkelvoudig is (geen vereniging van twee SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Hetzelfde als [`Validate`](../spatialreferencesystem/validate/), maar retourneer geen foutmelding. |
| [LocalDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/localdatum/) { get; } | Datum dat de meetmethode beschrijft. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/primemeridian/) { get; } | Gooit InvalidOperationException, omdat de lokale SRS geen nulmeridiaan heeft. |
| override [Type](../../aspose.gis.spatialreferencing/localspatialreferencesystem/type/) { get; } | Retourneer Local. |
| [Unit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/unit/) { get; } | Eenheid van deze SRS. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Retourneert de representatie van dit SRS als WKT-string. De resulterende WKT-string zal overeenkomen met de OGC 01-009-specificatie, meestal genaamd "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/)(int) | Haal [`Axis`](../axis/) op die de dimensie beschrijft. |
| override [GetUnit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getunit/)(int) | Haal [`Unit`](./unit/) van dimensie op. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/localspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Detecteert of dit SRS equivalent is aan een ander SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/localspatialreferencesystem/validate/)(out string) | Bepaal of dit SRS geldig is. Zie [`Validate`](../spatialreferencesystem/validate/) voor de beschrijving van de geldigheid. |

### Zie ook

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


