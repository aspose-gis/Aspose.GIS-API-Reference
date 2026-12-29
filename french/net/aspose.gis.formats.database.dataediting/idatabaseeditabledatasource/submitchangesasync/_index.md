---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IDatabaseEditableDataSource. Vous permet d'enregistrer les modifications accumulées dans la base de données"
type: docs
weight: 10
url: /fr/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Vous permet d'enregistrer les modifications accumulées dans la base de données.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| couche | VectorLayer | Une couche avec la capacité de suivre les modifications. |
| connexion | DbConnection | Une connexion ouverte à la base de données. |
| transaction | DbTransaction | Transaction |

### Valeur de retour

Tâche

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException |  |

## Remarques

Dans le cas où la couche n'a pas la capacité de suivre les modifications, une exception InvalidOperationException sera levée. Si la connexion n'est pas ouverte, l'exception InvalidOperationException sera levée.

### Voir aussi

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


