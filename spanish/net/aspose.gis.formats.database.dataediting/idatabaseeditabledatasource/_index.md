---
title: "Interfaz IDatabaseEditableDataSource"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource interfaz. El objeto que implementa esta interfaz tiene la capacidad de aceptar una capa con la capacidad de rastrear cambios y guardarlos en la base de datos."
type: docs
weight: 1720
url: /es/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

El objeto que implementa esta interfaz tiene la capacidad de aceptar una capa con la capacidad de rastrear cambios y guardarlos en la base de datos.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Le permite guardar los cambios acumulados en la base de datos. |

## Observaciones

Para obtener una capa rastreable, es necesario llamar a [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) al configurar la fuente de datos y luego recuperar la capa mediante [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Ver también

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


