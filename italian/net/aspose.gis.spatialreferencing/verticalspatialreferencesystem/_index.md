---
title: "Classe VerticalSpatialReferenceSystem"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem class. Il SRS verticale è un SRS unidimensionale che descrive le coordinate di altezza."
type: docs
weight: 4760
url: /it/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Il SRS verticale è un SRS monodimensionale che descrive le coordinate di altezza.

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Restituisce questo SRS convertito in [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Usa [`IsCompound`](../spatialreferencesystem/iscompound/) per verificare se la conversione è possibile. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Restituisce questo SRS convertito in [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per verificare se la conversione è possibile. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Restituisce questo SRS convertito in [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Restituisce questo SRS convertito in [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Restituisce questo SRS convertito in [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Usa [`Type`](../spatialreferencesystem/type/) per scoprire se la conversione è possibile. |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | Restituisce questo SRS. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | Restituisce 1, poiché il SRS verticale è sempre unidimensionale. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Se l'identificatore di questo oggetto è un identificatore EPSG, restituisce il suo codice. Altrimenti, restituisce -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | Lancia InvalidOperationException, poiché il SRS verticale non ha un datum geografico. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | Restituisce `false`, poiché il SRS verticale non ha un datum geografico. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | Restituisce `false`, poiché il SRS verticale non ha il meridiano primario. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Identificatore di questo oggetto identificabile. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Restituisce se questo SRS è composto (un'unione di due SRS). Le seguenti combinazioni di SRS in un SRS composto sono considerate valide: Geographic SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Geographic. Projected SRS + Vertical SRS, in tal caso il tipo di SRS composto sarà Projected. Se la combinazione di SRS differisce, il tipo di SRS composto sarà Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Restituisce se questo SRS è singolo (non un'unione di due SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Come [`Validate`](../spatialreferencesystem/validate/), ma non restituisce il messaggio di errore. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nome di questo oggetto. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | Lancia InvalidOperationException, poiché il SRS verticale non ha il meridiano primario. |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Restituisce Vertical. |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | Datum utilizzato in questo SRS. |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | Unità utilizzata in questo SRS. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Restituisce la rappresentazione di questo SRS come stringa WKT. La stringa WKT risultante corrisponderà alla specifica OGC 01-009, solitamente denominata "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | Ottieni [`Axis`](../axis/) che descrive la dimensione. |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | Ottieni [`Unit`](../unit/) della dimensione. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Rileva se questo SRS è equivalente a un altro SRS. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Crea una trasformazione da questo `SpatialReferenceSystem` a un altro `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | Determina se questo SRS è valido. Vedi [`Validate`](../spatialreferencesystem/validate/) per la descrizione della validità. |

### Vedi anche

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


