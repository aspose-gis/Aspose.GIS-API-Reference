---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método DatabaseQueryDataSourceBuilder. Configure la capa resultante para rastrear cambios y crear una fuente de datos que sincronice los cambios realizados"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Configure la capa resultante para rastrear cambios y cree un origen de datos para sincronizar los cambios realizados.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tableName | String | El nombre de la tabla donde se realizarán los cambios. |
| identityAttribute | String | Un atributo de una entidad que se tratará como identificador único de la entidad. |
| overwriteSameKey | Booleano | Si esta bandera se establece en true, entonces los elementos recién añadidos con un identificador único que ya está presente en la capa, el actual será sobrescrito, y los datos se leerán como actualizados si se encuentran diferencias. |
| dbFunc | String | Función que se suministrará en la consulta SQL para transformar datos binarios en la representación de datos geográficos de la base de datos actual. |

### Valor devuelto

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### Ver también

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


