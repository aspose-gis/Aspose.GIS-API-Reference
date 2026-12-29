---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo SpatialReferenceSystem. Crea un Sistema di Riferimento Spaziale locale"
type: docs
weight: 370
url: /it/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Crea un Sistema di Riferimento Spaziale locale.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del Sistema di Riferimento Spaziale. |
| datum | LocalDatum | Datum da utilizzare nel SRS. |
| unità | Unità | Unità da utilizzare nel SRS. |
| assi | ICollection`1 | Assi da utilizzare nel SRS. Deve essere non vuoto |
| identificatore | Identificatore | Identificatore, che verrà allegato al SRS. L'aggiunta di un Identificatore non modificherà gli altri parametri del SRS. Spetta a te garantire la coerenza dell'identificatore e dei parametri del SRS. |

### Valore di ritorno

Nuovo Sistema di Riferimento Spaziale locale.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Deve esserci almeno un asse. |
| InvalidOperationException | *assi* è vuoto. |
| ArgumentNullException | Qualsiasi argomento, tranne *identifier*, è nullo. |

### Vedi anche

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


