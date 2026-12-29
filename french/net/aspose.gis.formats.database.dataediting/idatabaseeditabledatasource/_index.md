---
title: "Interface IDatabaseEditableDataSource"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Interface Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource. L'objet qui implémente cette interface a la capacité d'accepter une couche avec la capacité de suivre les modifications et de les enregistrer dans la base de données."
type: docs
weight: 1720
url: /fr/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

L’objet qui implémente cette interface a la capacité d’accepter une couche avec la possibilité de suivre les modifications et de les enregistrer dans la base de données.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Méthodes

| Nom | Description |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Vous permet d'enregistrer les modifications accumulées dans la base de données. |

## Remarques

Pour obtenir une couche traçable, il faut appeler le [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) lors de la configuration de la source de données, puis récupérer la couche via [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Voir aussi

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


