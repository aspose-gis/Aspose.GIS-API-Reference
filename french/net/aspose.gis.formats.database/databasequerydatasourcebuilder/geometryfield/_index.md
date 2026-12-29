---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode DatabaseQueryDataSourceBuilder. Configure le nom du champ à partir duquel la géométrie sera extraite"
type: docs
weight: 40
url: /fr/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Configure le nom du champ à partir duquel la géométrie sera extraite.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| nom | String | Nom du champ de gemetry. |

### Valeur de retour

[`DatabaseQueryDataSourceBuilder`](../)

## Remarques

Format binaire actuellement pris en charge, c’est‑à‑dire du côté de la base de données les méthodes sont ST_AsBinary, ST_AsWKB, ST_AsEWKB. Et si vous utilisez des méthodes autres que Extended WKB, qui contient déjà l’identifiant srs (srid), vous devez utiliser un champ supplémentaire avec les informations srid et le configurer via [`SridField`](../sridfield/).

### Voir aussi

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


