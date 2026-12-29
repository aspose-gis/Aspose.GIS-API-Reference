---
title: "Classe DatabaseQueryDataSourceBuilder"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Formats.Database.DatabaseQueryDataSourceBuilder. Fournit la capacité de configurer une requête vers la base de données pour extraire des informations géospatiales"
type: docs
weight: 1750
url: /fr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/
---
## DatabaseQueryDataSourceBuilder class

Fournit la capacité de configurer une requête vers la base de données pour extraire des informations géospatiales.

```csharp
public class DatabaseQueryDataSourceBuilder
```

## Méthodes

| Nom | Description |
| --- | --- |
| [AddAttribute](../../aspose.gis.formats.database/databasequerydatasourcebuilder/addattribute/#addattribute)(string, AttributeDataType) | Configure le nom du champ qui contiendra les informations pour l'attribut de la fonctionnalité. |
| [AddAttribute](../../aspose.gis.formats.database/databasequerydatasourcebuilder/addattribute/#addattribute_1)(string, AttributeDataType, DbType) | Configure le nom du champ qui contiendra les informations pour l'attribut de la fonctionnalité. |
| [AsTrackableForChanges](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/)(string, string, bool, string) | Configurez la couche résultante pour suivre les modifications et créez une source de données afin de synchroniser les changements effectués. |
| [Build](../../aspose.gis.formats.database/databasequerydatasourcebuilder/build/)() | La méthode récupère une implémentation de [`IDatabaseDataSource`](../idatabasedatasource/) |
| [GeometryField](../../aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/)(string) | Configure le nom du champ à partir duquel la géométrie sera extraite. |
| [SridField](../../aspose.gis.formats.database/databasequerydatasourcebuilder/sridfield/)(string) | Configuration du nom du champ de requête qui contiendra l'identifiant du système de référence spatiale (srid). |
| [UseExternalSrsFromQuery](../../aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/)(string) | Vous permet de configurer la source de données pour utiliser des données de systèmes de référence spatiale tierces, en contournant les données préinstallées dans la bibliothèque Aspose.GIS. |

### Voir aussi

* namespace [Aspose.Gis.Formats.Database](../../aspose.gis.formats.database/)
* assembly [Aspose.GIS](../../)


