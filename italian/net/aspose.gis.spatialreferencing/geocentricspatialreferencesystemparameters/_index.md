---
title: "Classe GeocentricSpatialReferenceSystemParameters"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystemParameters. Parametri per creare un SRS geocentrico. I parametri hanno valori predefiniti ragionevoli, quindi dovrai assegnarne solo alcuni. Se assegni null a qualsiasi parametro verrà utilizzato il valore predefinito."
type: docs
weight: 4550
url: /it/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/
---
## GeocentricSpatialReferenceSystemParameters class

Parametri per creare un SRS geocentrico. I parametri hanno valori predefiniti ragionevoli, quindi dovrai assegnarne solo alcuni. Se assegni `null` a qualsiasi parametro, verrà utilizzato un valore predefinito.

```csharp
public class GeocentricSpatialReferenceSystemParameters
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GeocentricSpatialReferenceSystemParameters](geocentricspatialreferencesystemparameters/)() | Il costruttore predefinito. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/axisesorder/) { get; set; } | Ordine degli assi. Predefinito è XYZ. |
| [Datum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/datum/) { get; set; } | Datum del SRS geocentrico. Il valore predefinito è [`Wgs84`](../geographicdatum/wgs84/). |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/linearunit/) { get; set; } | Unità da utilizzare in questo SRS. Predefinito è [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/name/) { get; set; } | Nome del SRS geocentrico. Il valore predefinito è "Unnamed". |
| [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/primemeridian/) { get; set; } | Meridiano primario di questo SRS. Il valore predefinito è [`Greenwich`](../primemeridian/greenwich/). |
| [XAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/xaxis/) { get; set; } | Asse del SRS geocentrico che descrive la dimensione 'X' (asse che punta al meridiano primario). |
| [YAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/yaxis/) { get; set; } | Asse del SRS geocentrico che descrive la dimensione 'Y' (asse che punta a sinistra o a destra dell'asse X sul piano equatoriale). Predefinito è l'asse con direzione Est. |
| [ZAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/zaxis/) { get; set; } | Asse del SRS geocentrico che descrive la dimensione 'Z' (asse che punta al polo nord o sud). Predefinito è l'asse con direzione Nord. |

### Vedi anche

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


