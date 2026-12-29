---
title: "Class ProjectedSpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem class. Een geprojecteerd SRS is het resultaat van het toepassen van een projectie op een geografisch SRS. Een geprojecteerd SRS kan tweedimensionaal of driedimensionaal zijn. Als een geprojecteerd SRS driedimensionaal is, is het eigenlijk een samengesteld SRS van een tweedimensionaal geprojecteerd SRS en een eendimensionaal verticaal SRS"
type: docs
weight: 4670
url: /nl/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Geprojecteerde SRS is het resultaat van het toepassen van een projectie op een geografische SRS. Een geprojecteerde SRS kan tweedimensionaal of driedimensionaal zijn. Als een geprojecteerde SRS driedimensionaal is, dan is het eigenlijk een samengestelde SRS van een tweedimensionale geprojecteerde SRS en een eendimensionale verticale SRS.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Eenheid die wordt gebruikt voor hoekwaarden in dit SRS en voor hoekparameters van [`Projection`](./projection/). Komt overeen met de hoekeenheid van [`Base`](./base/). |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Retourneert dit SRS geconverteerd naar [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gebruik [`IsCompound`](../spatialreferencesystem/iscompound/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Retourneert dit SRS geconverteerd naar [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Retourneert dit SRS geconverteerd naar [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Retourneert dit SRS geconverteerd naar [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Retourneer dit. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Retourneert dit SRS geconverteerd naar [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gebruik [`Type`](../spatialreferencesystem/type/) om te achterhalen of conversie mogelijk is. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Volgorde van assen in dit SRS. Als dit SRS niet geldig is en verkeerde asrichtingen heeft, wordt Invalid geretourneerd. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | Geografisch SRS waarop [`Projection`](./projection/) is toegepast om dit SRS te verkrijgen. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Retourneert het aantal dimensies in dit SRS. Voor een geprojecteerd SRS kan dit zijn: twee - als dit een enkel geprojecteerd SRS is. drie - als dit een samengesteld SRS is, dat bestaat uit een enkel, tweedimensionaal, geprojecteerd SRS en een verticaal SRS, dat een derde dimensie toevoegt. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Als de identifier van dit object een EPSG-identifier is, retourneer dan de code. Anders - retourneer -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Retourneert het geografische datum van dit SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Retourneert true, aangezien een geprojecteerd SRS altijd een primaire meridiaan heeft. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Retourneert true, aangezien een geprojecteerd SRS altijd een primaire meridiaan heeft. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identifier van dit identificeerbare object. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Retourneert of dit SRS samengesteld is (een vereniging van twee SRS). De volgende combinaties van SRS in een samengesteld SRS worden als geldig beschouwd: Geographic SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Geographic zijn. Projected SRS + Vertical SRS, in dit geval zal het type van het samengestelde SRS Projected zijn. Als de combinatie van SRS's verschilt, zal het type van het samengestelde SRS Unknown zijn. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Retourneert of dit SRS enkelvoudig is (geen vereniging van twee SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Hetzelfde als [`Validate`](../spatialreferencesystem/validate/), maar retourneer geen foutmelding. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Eenheid die wordt gebruikt voor lineaire dimensies in dit SRS en voor lineaire parameters van [`Projection`](./projection/). |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Naam van dit object. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Retourneert de primaire meridiaan van dit SRS. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Projectie die is toegepast op [`Base`](./base/) om dit SRS te verkrijgen. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Retourneert Projected. |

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


