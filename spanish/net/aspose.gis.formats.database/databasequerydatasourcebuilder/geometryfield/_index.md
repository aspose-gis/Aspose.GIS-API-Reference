---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método DatabaseQueryDataSourceBuilder. Configura el nombre del campo del cual se extraerá la geometría"
type: docs
weight: 40
url: /es/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Configura el nombre del campo del cual se extraerá la geometría.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre del campo de geometría. |

### Valor devuelto

[`DatabaseQueryDataSourceBuilder`](../)

## Observaciones

Formato binario actualmente soportado, es decir, del lado de la base de datos los métodos son ST_AsBinary, ST_AsWKB, ST_AsEWKB. Y si utilizas métodos diferentes a Extended WKB, que ya contiene el id srs (srid), deberías usar un campo adicional con información srid y configurarlo mediante [`SridField`](../sridfield/).

### Ver también

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


