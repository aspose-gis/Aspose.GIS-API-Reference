---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea un SRS proiettato da parametri personalizzati"
type: docs
weight: 380
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Crea un SRS proiettato da parametri personalizzati.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| parametri | ProjectedSpatialReferenceSystemParameters | Parametri da cui creare. |
| identificatore | Identificatore | Identificatore, che verrà allegato al SRS. L'aggiunta di un Identificatore non modificherà gli altri parametri del SRS. Spetta a te garantire la coerenza dell'identificatore e dei parametri del SRS. |

### Valore di ritorno

Nuovo SRS proiettato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il SRS di base nei parametri è `null`. Il metodo di proiezione nei parametri è `null`. |

### Vedi anche

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


