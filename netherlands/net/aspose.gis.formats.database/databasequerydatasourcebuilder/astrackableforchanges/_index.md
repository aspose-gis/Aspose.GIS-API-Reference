---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "DatabaseQueryDataSourceBuilder method. Configureer de resulterende laag om wijzigingen bij te houden en maak een gegevensbron om de aangebrachte wijzigingen te synchroniseren"
type: docs
weight: 20
url: /nl/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Configureer de resulterende laag om wijzigingen bij te houden en maak een gegevensbron om de aangebrachte wijzigingen te synchroniseren.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| tableName | String | De naam van de tabel waarin de wijzigingen worden aangebracht. |
| identityAttribute | String | Een attribuut van een feature dat wordt beschouwd als de unieke identificatie van de feature. |
| overwriteSameKey | Boolean | Als deze vlag op true is ingesteld, worden nieuw toegevoegde objecten met een unieke identifier die al in de laag aanwezig is, overschreven, en worden de gegevens gelezen als bijgewerkt als er verschillen worden gevonden. |
| dbFunc | String | Functie die wordt geleverd in de SQL-query om binaire gegevens om te zetten naar een geografische gegevensrepresentatie van de huidige database. |

### Retourwaarde

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Zie ook

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


