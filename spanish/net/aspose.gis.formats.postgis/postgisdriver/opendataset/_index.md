---
title: "PostGisDriver.OpenDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método PostGisDriver. Abre el conjunto de datos"
type: docs
weight: 30
url: /es/net/aspose.gis.formats.postgis/postgisdriver/opendataset/
---
## PostGisDriver.OpenDataset method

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
* class [PostGisDriver](../)
* namespace [Aspose.Gis.Formats.PostGis](../../postgisdriver/)
* assembly [Aspose.GIS](../../../)


