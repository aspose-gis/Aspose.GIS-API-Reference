---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "SpatialReferenceSystem metodo. Crea un SRS verticale"
type: docs
weight: 390
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Crea un SRS verticale.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del SRS. Se `null`. |
| verticalDatum | VerticalDatum | Datum da utilizzare nel SRS. |
| verticalUnit | Unit | Unità da utilizzare nel SRS. Se `null`, verrà usata [`Meter`](../../unit/meter/). |
| verticalAxis | Axis | Asse con direzione "up" o "down", da utilizzare nel SRS. Se `null`, verrà usato l'asse con direzione up. |
| identificatore | Identificatore | Identificatore, che verrà allegato al SRS. L'aggiunta di un Identificatore non modificherà gli altri parametri del SRS. Spetta a te garantire la coerenza dell'identificatore e dei parametri del SRS. |

### Valore di ritorno

Nuovo SRS verticale.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | La direzione di *verticalAxis* non è up o down. |
| ArgumentNullException | Alcuni dei parametri richiesti sono null. |

### Vedi anche

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


