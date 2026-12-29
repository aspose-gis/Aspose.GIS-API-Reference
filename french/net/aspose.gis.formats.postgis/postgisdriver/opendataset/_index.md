---
title: "PostGisDriver.OpenDataset"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode PostGisDriver. Ouvre l'ensemble de données"
type: docs
weight: 30
url: /fr/net/aspose.gis.formats.postgis/postgisdriver/opendataset/
---
## PostGisDriver.OpenDataset method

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
* class [PostGisDriver](../)
* namespace [Aspose.Gis.Formats.PostGis](../../postgisdriver/)
* assembly [Aspose.GIS](../../../)


