---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "GeographicDatum costruttore. Crea una nuova istanza"
type: docs
weight: 10
url: /it/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Crea una nuova istanza.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome di questo datum. |
| ellipsoid | Ellipsoid | Ellissoide di questo datum. Non può essere nullo. |
| toWgs84Parameters | BursaWolfParameters | Parametri che possono essere forniti alla formula bursa wolf, per convertire le coordinate di questo datum in coordinate nel datum WGS84. Se questo datum è vicino a WGS84 e non è necessaria alcuna trasformazione, passa i parametri bursa wolf con tutti i valori impostati a 0. Se nullo, ToWgs84 sarà impostato ai parametri [`IsNull`](../../bursawolfparameters/isnull/). |
| identificatore | Identificatore | Identificatore di questo datum. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | ellipsoid è nullo. |

### Vedi anche

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


