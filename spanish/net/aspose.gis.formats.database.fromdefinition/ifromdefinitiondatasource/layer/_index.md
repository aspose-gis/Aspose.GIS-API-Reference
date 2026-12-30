---
title: "IFromDefinitionDataSource.Layer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad de IFromDefinitionDataSource. Propiedad que devuelve un objeto que implementa IQueryable y permite realizar consultas LINQ contra una base de datos."
type: docs
weight: 10
url: /es/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/
---
## IFromDefinitionDataSource.Layer property

Propiedad que devuelve un objeto que implementa un IQueryable que permite realizar consultas LINQ contra una base de datos.

```csharp
public IQueryable<Feature> Layer { get; }
```

### Valor devuelto

IQueryable

## Observaciones

Además, la consulta puede ejecutarse de forma estándar mediante ToArray() o ToList() de manera sincrónica, o de forma asíncrona utilizando la extracción de toda la capa [`ToVectorLayerAsync`](../../queryablelayerextension/tovectorlayerasync/).

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* interface [IFromDefinitionDataSource](../)
* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../ifromdefinitiondatasource/)
* assembly [Aspose.GIS](../../../)


