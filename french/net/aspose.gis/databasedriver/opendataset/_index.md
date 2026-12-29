---
title: "DatabaseDriver.OpenDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode DatabaseDriver. Ouvre le jeu de données"
type: docs
weight: 10
url: /fr/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Ouvre l'ensemble de données.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| connexion | IDbConnection | Connexion ouverte à la base de données. |

### Valeur de retour

Une instance de [`Dataset`](../../dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La connexion est `null`. |
| [GisException](../../gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


