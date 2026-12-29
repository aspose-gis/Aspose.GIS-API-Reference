---
title: "Interface IFromDefinitionDataSource"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Interface Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource. Fournit la capacité de lire des données géospatiales depuis la base de données via LINQ et de les mettre à jour"
type: docs
weight: 1770
url: /fr/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Fournit la capacité de lire des données géospatiales depuis la base de données via LINQ et de les mettre à jour.

```csharp
public interface IFromDefinitionDataSource
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Propriété qui renvoie un objet implémentant IQueryable et permettant d'effectuer des requêtes LINQ contre une base de données. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Permet de créer une couche vide. Cela peut être utile lors de l'ajout d'un nouvel enregistrement à la base de données. Mais plus tard, la couche peut être utilisée pour modifier les enregistrements nouvellement ajoutés. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Permet d'enregistrer la modification accumulée dans la dernière couche extraite. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Configuration obligatoire, connexion actuelle. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Paramètre non obligatoire, au cas où il serait nécessaire d'exécuter un ensemble d'opérations au sein d'une transaction. |

### Voir aussi

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


