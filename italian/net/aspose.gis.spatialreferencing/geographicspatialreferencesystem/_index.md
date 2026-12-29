---
title: "Classe GeographicSpatialReferenceSystem"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. Un SRS geografico è un SRS basato su longitudine e latitudine. Un SRS geografico può essere bidimensionale o tridimensionale. Se il SRS geografico è tridimensionale, è in realtà un SRS composto da un SRS bidimensionale e un SRS verticale."
type: docs
weight: 4580
url: /it/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Un SRS geografico è un SRS basato su longitudine e latitudine. Un SRS geografico può essere bidimensionale o tridimensionale. Se il SRS geografico è tridimensionale, allora è in realtà un SRS composto da un SRS bidimensionale e un SRS verticale.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Unità, utilizzata per le dimensioni angolari, in questo SRS. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Restituisce questo SRS convertito in [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Usa [`IsCompound`](../spatialreferencesystem/iscompound/) per verificare se la conversione è possibile. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Restituisce questo SRS convertito in [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per verificare se la conversione è possibile. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Restituisce questo. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Restituisce questo SRS convertito in [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Restituisce questo SRS convertito in [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Restituisce questo SRS convertito in [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per verificare se la conversione è possibile. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Ordine degli assi in questo SRS. Se questo SRS non è valido e ha direzioni degli assi errate, viene restituito Invalid. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Restituisce il conteggio delle dimensioni in questo SRS. Per un SRS geografico può essere: due - se è un singolo SRS geografico. tre - se è un SRS composto, che consiste in un singolo SRS geografico bidimensionale e un SRS verticale, che aggiunge la terza dimensione. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Se l'identificatore di questo oggetto è un identificatore EPSG, restituisce il suo codice. Altrimenti, restituisce -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Restituisce il datum geografico di questo SRS. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Restituisce `true`, poiché i SRS geografici hanno sempre il meridiano primario. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Restituisce `true`, poiché i SRS geografici hanno sempre il meridiano primario. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificatore di questo oggetto identificabile. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Restituisce se questo SRS è composto (un'unione di due SRS). Le seguenti combinazioni di SRS in un SRS composto sono considerate valide: Geographic SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Geographic. Projected SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Projected. Se la combinazione di SRS differisce, il tipo di SRS composto sarà Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Restituisce se questo SRS è singolo (non un'unione di due SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Come [`Validate`](../spatialreferencesystem/validate/), ma non restituisce il messaggio di errore. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nome di questo oggetto. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Restituisce il meridiano primario di questo SRS. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Restituisce Geographic. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Restituisce la rappresentazione di questo SRS come stringa WKT. La stringa WKT risultante corrisponderà alla specifica OGC 01-009, solitamente denominata "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Ottieni [`Axis`](../axis/) che descrive la dimensione. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Ottieni [`Unit`](../unit/) della dimensione. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Rileva se questo SRS è equivalente a un altro SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Determina se questo SRS è valido. |

### Vedi anche

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


