---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea un SRS composto"
type: docs
weight: 340
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Crea un SRS composto.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del nuovo SRS. |
| head | SpatialReferenceSystem | SRS di testa del nuovo SRS. |
| tail | SpatialReferenceSystem | SRS di coda del nuovo SRS. |
| identificatore | Identificatore | Identificatore, che verrà allegato al SRS. L'aggiunta di un Identificatore non modificherà gli altri parametri del SRS. Spetta a te garantire la coerenza dell'identificatore e dei parametri del SRS. |

### Valore di ritorno

Nuovo SRS composto.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Qualsiasi argomento diverso da *identifier* è `null`. |
| InvalidOperationException | *head* o *tail* sono SRS composti di per sé. |

### Vedi anche

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


