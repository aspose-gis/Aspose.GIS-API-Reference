---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "DatabaseQueryDataSourceBuilder-Methode. Konfiguration der resultierenden Ebene, um Änderungen zu verfolgen und eine Datenquelle zu erstellen, die die vorgenommenen Änderungen synchronisiert"
type: docs
weight: 20
url: /de/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Konfigurieren Sie die resultierende Ebene, um Änderungen zu verfolgen, und erstellen Sie eine Datenquelle, um die vorgenommenen Änderungen zu synchronisieren.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| tableName | String | Der Name der Tabelle, in der die Änderungen vorgenommen werden. |
| identityAttribute | String | Ein Attribut eines Features, das als eindeutige Identifizierung des Features behandelt wird. |
| overwriteSameKey | Boolean | Wenn dieses Flag auf true gesetzt ist, werden neu hinzugefügte Features mit einer eindeutigen Kennung, die bereits in der Ebene vorhanden ist, überschrieben, und die Daten werden als aktualisiert gelesen, wenn Unterschiede gefunden werden. |
| dbFunc | String | Funktion, die in der SQL‑Abfrage bereitgestellt wird, um Binärdaten in die geografische Datenrepräsentation der aktuellen Datenbank zu transformieren. |

### Rückgabewert

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Siehe auch

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


