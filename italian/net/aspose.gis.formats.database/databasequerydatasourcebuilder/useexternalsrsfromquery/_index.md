---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo DatabaseQueryDataSourceBuilder. Consente di configurare la fonte dati per utilizzare dati di sistemi di riferimento spaziali di terze parti aggirando i dati preinstallati nella libreria Aspose.GIS"
type: docs
weight: 60
url: /it/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Consente di configurare la fonte dati per utilizzare dati di sistemi di riferimento spaziale di terze parti, aggirando i dati preinstallati nella libreria Aspose.GIS.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| srsQuery | String | Query per recuperare informazioni sui sistemi di coordinate spaziali aggiuntivi utilizzati nella query principale per recuperare le feature. |

### Valore di ritorno

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Osservazioni

È importante sapere che, in caso di assenza nella lista dei sistemi di riferimento spaziali estratti in anticipo dal database ma utilizzati nella query principale, la libreria proverà a utilizzare il srs integrato. Esempio di query: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Vedi anche

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


