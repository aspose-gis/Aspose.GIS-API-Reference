---
title: "Interfaz IFromDefinitionDataSource"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Interfaz Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource. Proporciona la capacidad de leer datos geoespaciales de la base de datos a través de LINQ y actualizarlos"
type: docs
weight: 1770
url: /es/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Proporciona la capacidad de leer datos geoespaciales de la base de datos mediante LINQ y actualizarlos.

```csharp
public interface IFromDefinitionDataSource
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Propiedad que devuelve un objeto que implementa un IQueryable que permite realizar consultas LINQ contra una base de datos. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Permite crear una capa vacía. Esto puede ser útil al agregar un nuevo registro a la base de datos. Pero luego la capa puede usarse para editar los registros recién añadidos. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Permite guardar el cambio acumulado en la última capa extraída. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Configuración obligatoria, conexión actual. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | No es una configuración obligatoria, en caso de que sea necesario realizar un conjunto de operaciones dentro de una transacción. |

### Ver también

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


