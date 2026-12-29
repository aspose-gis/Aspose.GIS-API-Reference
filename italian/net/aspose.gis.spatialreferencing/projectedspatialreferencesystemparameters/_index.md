---
title: "Classe ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters class. Parametri per creare un SRS proiettato. Alcuni parametri hanno valori predefiniti. Alcuni parametri hanno valori predefiniti ragionevoli, quindi non è necessario assegnare solo quelli. Se assegni null a tali parametri verrà utilizzato un valore predefinito. ProjectionMethodName e Base non hanno valori predefiniti, è necessario assegnare un valore non null a queste proprietà."
type: docs
weight: 4680
url: /it/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Parametri per creare un SRS proiettato. Alcuni parametri hanno valori predefiniti. Alcuni parametri hanno valori predefiniti ragionevoli, quindi non è necessario assegnare solo quelli. Se assegni `null` a tali parametri, verrà utilizzato un valore predefinito. [`ProjectionMethodName`](./projectionmethodname/) e [`Base`](./base/) non hanno valori predefiniti: è necessario assegnare un valore non `null` a queste proprietà.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Ordine degli assi. Predefinito è XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | SRS geografico di base (SRS a cui viene applicata la proiezione). È NECESSARIO impostare questa proprietà a un valore non `null` per creare un SRS valido, questa proprietà non ha alcun valore predefinito. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Unità da utilizzare in questo SRS. Il valore predefinito è [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Nome del SRS proiettato. Il valore predefinito è "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Identificatore del metodo di proiezione. Non esiste un valore predefinito, è possibile impostare questo parametro a un valore non `null` se si desidera associare un identificatore alla proiezione. Se lo fai, spetta a te garantire che l'identificatore sia coerente con il nome del metodo di proiezione (il nome del metodo di proiezione non cambierà quando imposti questa proprietà). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Nome del metodo di proiezione. Non esiste un valore predefinito e È NECESSARIO impostare questo parametro a un valore non `null`, poiché un SRS proiettato senza nome di proiezione è inutile. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Asse che descrive la dimensione X (orizzontale). Predefinito è l'asse con direzione est. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Asse che descrive la dimensione Y (verticale). Predefinito è l'asse con direzione nord. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Aggiunge un parametro di proiezione a questo SRS. Se un parametro con lo stesso nome è già stato aggiunto, lo aggiorna. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Ottiene il parametro di proiezione con il nome specificato. |

### Vedi anche

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


