---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS för .NET API-referens"
description: "DatabaseQueryDataSourceBuilder-metoden. Konfigurera det resulterande lagret för att spåra ändringar och skapa en datakälla för att synkronisera de gjorda ändringarna"
type: docs
weight: 20
url: /sv/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Konfigurera det resulterande lagret för att spåra ändringar och skapa en datakälla för att synkronisera de gjorda ändringarna.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| tableName | String | Namnet på tabellen där ändringarna kommer att göras. |
| identityAttribute | String | Ett attribut för ett objekt som kommer att behandlas som unikt identifierande för objektet. |
| overwriteSameKey | Boolean | Om denna flagga är satt till true, kommer nyinlagda funktioner med ett unikt identifierare som redan finns i lagret att skriva över det befintliga, och data kommer att läsas som uppdaterade om skillnader upptäcks. |
| dbFunc | String | Funktion som kommer att tillhandahållas i SQL-frågan för att omvandla binär data till geografisk datarapresentation av den aktuella databasen. |

### Returvärde

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Se även

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


