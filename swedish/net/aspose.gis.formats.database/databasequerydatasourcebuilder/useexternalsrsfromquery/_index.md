---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS för .NET API-referens"
description: "DatabaseQueryDataSourceBuilder metod. Tillåter dig att konfigurera datakällan att använda tredjepartsdata för rumsliga referenssystem och kringgå de förinstallerade data i Aspose.GIS-biblioteket"
type: docs
weight: 60
url: /sv/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Tillåter dig att konfigurera datakällan för att använda tredjepartsdata för rumsliga referenssystem, och kringgå de förinstallerade data i Aspose.GIS-biblioteket.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| srsQuery | String | Fråga för att hämta information om ytterligare rumsliga koordinatsystem som används i huvudfrågan för att hämta funktioner. |

### Returvärde

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Anmärkningar

Det är viktigt att veta att om ett rumsligt referenssystem saknas i listan som extraherats i förväg från databasen men används i huvudfrågan, kommer biblioteket att försöka använda det inbyggda srs. Exempel på fråga: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Se även

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


