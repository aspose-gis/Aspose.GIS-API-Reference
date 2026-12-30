---
title: "DatabaseDriver.OpenDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método DatabaseDriver. Abre el conjunto de datos."
type: docs
weight: 10
url: /es/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Abre el conjunto de datos.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| conexión | IDbConnection | Conexión abierta a la base de datos. |

### Valor devuelto

Una instancia de [`Dataset`](../../dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La conexión es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


