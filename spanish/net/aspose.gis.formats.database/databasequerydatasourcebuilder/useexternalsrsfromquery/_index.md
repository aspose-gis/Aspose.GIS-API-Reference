---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método DatabaseQueryDataSourceBuilder. Permite configurar la fuente de datos para usar datos de sistemas de referencia espacial de terceros, omitiendo los datos preinstalados en la biblioteca Aspose.GIS"
type: docs
weight: 60
url: /es/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Le permite configurar el origen de datos para usar datos de sistemas de referencia espacial de terceros, omitiendo los datos preinstalados en la biblioteca Aspose.GIS.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| srsQuery | String | Consulta para obtener información sobre sistemas de coordenadas espaciales adicionales utilizados en la consulta principal para recuperar entidades. |

### Valor devuelto

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Observaciones

Es importante saber que, en caso de ausencia en la lista de sistemas de referencia espacial extraídos previamente de la base de datos pero usados en la consulta principal, la biblioteca intentará usar el srs incorporado. Ejemplo de consulta: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Ver también

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


