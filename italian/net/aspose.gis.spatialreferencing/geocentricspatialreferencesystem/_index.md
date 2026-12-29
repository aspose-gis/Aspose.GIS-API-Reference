---
title: "Classe GeocentricSpatialReferenceSystem"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystem. Il Geocentric SRS è un SRS cartesiano tridimensionale con origine al centro della Terra."
type: docs
weight: 4540
url: /it/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/
---
## GeocentricSpatialReferenceSystem class

Il SRS geocentrico è un SRS cartesiano tridimensionale con origine al centro della Terra.

```csharp
public class GeocentricSpatialReferenceSystem : SpatialReferenceSystem
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Restituisce questo SRS convertito in [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Usa [`IsCompound`](../spatialreferencesystem/iscompound/) per verificare se la conversione è possibile. |
| override [AsGeocentric](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/asgeocentric/) { get; } | Restituisci questo. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Restituisce questo SRS convertito in [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Restituisce questo SRS convertito in [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Restituisce questo SRS convertito in [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Restituisce questo SRS convertito in [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per verificare se la conversione è possibile. |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/axisesorder/) { get; } | Ordine degli assi in questo SRS. Se questo SRS non è valido e ha direzioni degli assi errate, viene restituito Invalid. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/dimensionscount/) { get; } | Restituisce 3, poiché il Geocentric SRS è sempre tridimensionale. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Se l'identificatore di questo oggetto è un identificatore EPSG, restituisce il suo codice. Altrimenti, restituisce -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/geographicdatum/) { get; } | Restituisce il datum geografico di questo SRS. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasgeographicdatum/) { get; } | Restituisce `true`, poiché il Geocentric SRS ha sempre un datum geografico. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/hasprimemeridian/) { get; } | Restituisce `true`, poiché il Geocentric SRS ha sempre il meridiano primario. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificatore di questo oggetto identificabile. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Restituisce se questo SRS è composto (un'unione di due SRS). Le seguenti combinazioni di SRS in un SRS composto sono considerate valide: Geographic SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Geographic. Projected SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Projected. Se la combinazione di SRS differisce, il tipo di SRS composto sarà Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Restituisce se questo SRS è singolo (non un'unione di due SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Come [`Validate`](../spatialreferencesystem/validate/), ma non restituisce il messaggio di errore. |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/linearunit/) { get; } | Unità, utilizzata in questo SRS. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nome di questo oggetto. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/primemeridian/) { get; } | Restituisce il meridiano primario di questo SRS. |
| override [Type](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/type/) { get; } | Restituisce Geocentric. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Restituisce la rappresentazione di questo SRS come stringa WKT. La stringa WKT risultante corrisponderà alla specifica OGC 01-009, solitamente denominata "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/)(int) | Ottieni [`Axis`](../axis/) che descrive la dimensione. |
| override [GetUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getunit/)(int) | Ottieni [`Unit`](../unit/) della dimensione. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Rileva se questo SRS è equivalente a un altro SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystem/validate/)(out string) | Determina se questo SRS è valido. Vedi [`Validate`](../spatialreferencesystem/validate/) per la descrizione della validità. |

### Vedi anche

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


