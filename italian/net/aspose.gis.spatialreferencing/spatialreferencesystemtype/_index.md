---
title: "Enum SpatialReferenceSystemType"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Rappresenta il tipo di sistema di riferimento spaziale"
type: docs
weight: 4720
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Rappresenta il tipo di sistema di riferimento spaziale.

```csharp
public enum SpatialReferenceSystemType
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Unknown | `0` | Valore predefinito. Può essere restituito da [`Type`](../spatialreferencesystem/type/) se questo è un SRS composto con una combinazione non valida di SRS sottostanti. Vedi [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Il SRS geografico si basa su longitudine angolare e latitudine angolare. Il SRS geografico può essere convertito in [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) tramite il metodo [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | Il SRS geocentrico è un SRS cartesiano tridimensionale con origine al centro della Terra. Il SRS geocentrico può essere convertito in [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) tramite il metodo [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | Il SRS proiettato si basa su X lineare e Y lineare. È il risultato dell'applicazione di una proiezione su un SRS geografico. Il SRS proiettato può essere convertito in [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) tramite il metodo [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | Il SRS verticale descrive la coordinata di altezza lineare. Il SRS verticale può essere convertito in [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) tramite il metodo [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | Il SRS locale relaziona le coordinate a qualche oggetto, diverso dalla Terra. Il SRS locale può essere convertito in [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) tramite il metodo [`AsLocal`](../spatialreferencesystem/aslocal/). |

### Vedi anche

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


