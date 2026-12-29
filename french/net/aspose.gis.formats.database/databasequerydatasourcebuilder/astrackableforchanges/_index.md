---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode DatabaseQueryDataSourceBuilder. Configure la couche résultante pour suivre les modifications et crée une source de données afin de synchroniser les changements effectués"
type: docs
weight: 20
url: /fr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Configurez la couche résultante pour suivre les modifications et créez une source de données afin de synchroniser les changements effectués.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Paramètre | Type | Description |
| --- | --- | --- |
| tableName | String | Nom de la table où les modifications seront effectuées. |
| identityAttribute | String | Un attribut d'un objet géographique qui sera considéré comme identifiant unique de cet objet. |
| overwriteSameKey | Booléen | Si ce drapeau est défini sur true, alors les nouvelles entités ajoutées avec un identifiant unique déjà présent dans la couche seront écrasées, et les données seront lues comme mises à jour si des différences sont détectées. |
| dbFunc | String | Fonction qui sera fournie dans la requête SQL pour transformer les données binaires en représentation géographique des données de la base de données actuelle. |

### Valeur de retour

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Voir aussi

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


