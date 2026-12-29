---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo DatabaseQueryDataSourceBuilder. Configura lo strato risultante per tracciare le modifiche e crea un'origine dati per sincronizzare le modifiche apportate"
type: docs
weight: 20
url: /it/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Configura lo strato risultante per tenere traccia delle modifiche e crea una fonte dati per sincronizzare le modifiche apportate.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| tableName | String | Il nome della tabella in cui verranno apportate le modifiche. |
| identityAttribute | String | Un attributo di una feature che verrà trattato come identificatore univoco della feature. |
| overwriteSameKey | Boolean | Se questo flag è impostato su true, le nuove feature aggiunte con un identificatore unico già presente nello strato verranno sovrascritte, e i dati saranno letti come aggiornati se vengono trovate differenze. |
| dbFunc | String | Funzione che verrà fornita nella query SQL per trasformare i dati binari nella rappresentazione geografica dei dati del database corrente. |

### Valore di ritorno

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Vedi anche

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


