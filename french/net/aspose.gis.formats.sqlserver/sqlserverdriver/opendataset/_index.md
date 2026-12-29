---
title: "SqlServerDriver.OpenDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SqlServerDriver. Ouvre l'ensemble de données"
type: docs
weight: 10
url: /fr/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

Ouvre l'ensemble de données.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| connexion | IDbConnection | Connexion ouverte à la base de données. |

### Valeur de retour

Une instance de [`Dataset`](../../../aspose.gis/dataset/).

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | La connexion est `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Erreur lors de la lecture de l'ensemble de données. |
| IOException | Une erreur d’E/S s’est produite. |

### Voir aussi

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


