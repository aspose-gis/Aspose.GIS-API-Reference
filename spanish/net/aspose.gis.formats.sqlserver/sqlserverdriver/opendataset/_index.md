---
title: "SqlServerDriver.OpenDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SqlServerDriver. Abre el conjunto de datos"
type: docs
weight: 10
url: /es/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

Abre el conjunto de datos.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| conexión | IDbConnection | Conexión abierta a la base de datos. |

### Valor devuelto

Una instancia de [`Dataset`](../../../aspose.gis/dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La conexión es `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


