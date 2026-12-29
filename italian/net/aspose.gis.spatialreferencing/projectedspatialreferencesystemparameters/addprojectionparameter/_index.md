---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "ProjectedSpatialReferenceSystemParameters method. Aggiunge un parametro di proiezione a questo SRS. Se un parametro con lo stesso nome è già stato aggiunto, lo aggiorna."
type: docs
weight: 100
url: /it/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Aggiunge un parametro di proiezione a questo SRS. Se un parametro con lo stesso nome è già stato aggiunto, lo aggiorna.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| parameterName | String | Nome del parametro di proiezione. |
| value | Double | Valore del parametro. L'unità del valore deve essere in [`LinearUnit`](../linearunit/) o [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) di [`Base`](../base/). |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | *parameterName* è nullo. |

### Vedi anche

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


