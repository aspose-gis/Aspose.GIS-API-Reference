---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode DatabaseQueryDataSourceBuilder. Vous permet de configurer la source de données pour utiliser des données de système de référence spatiale tierces en contournant les données préinstallées dans la bibliothèque Aspose.GIS."
type: docs
weight: 60
url: /fr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Vous permet de configurer la source de données pour utiliser des données de systèmes de référence spatiale tierces, en contournant les données préinstallées dans la bibliothèque Aspose.GIS.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| srsQuery | String | Requête pour récupérer des informations sur les systèmes de coordonnées spatiales supplémentaires utilisés dans la requête principale pour récupérer les entités. |

### Valeur de retour

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Remarques

Il est important de savoir que, en cas d'absence dans la liste des systèmes de référence spatiale extraits à l'avance de la base de données mais utilisés dans la requête principale, la bibliothèque tentera d'utiliser le srs intégré. Exemple de requête : SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Voir aussi

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


