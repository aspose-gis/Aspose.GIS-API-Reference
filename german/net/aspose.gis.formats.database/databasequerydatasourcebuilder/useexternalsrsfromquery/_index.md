---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "DatabaseQueryDataSourceBuilder-Methode. Ermöglicht die Konfiguration der Datenquelle, um Drittanbieter-Spatial-Reference-System-Daten zu verwenden und die vorinstallierten Daten in der Aspose.GIS-Bibliothek zu umgehen."
type: docs
weight: 60
url: /de/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Ermöglicht die Konfiguration der Datenquelle zur Verwendung von Drittanbieter-Daten für räumliche Referenzsysteme, wobei die vorinstallierten Daten in der Aspose.GIS-Bibliothek umgangen werden.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| srsQuery | String | Abfrage zum Abrufen von Informationen über zusätzliche räumliche Koordinatensysteme, die in der Hauptabfrage zum Abrufen von Features verwendet werden. |

### Rückgabewert

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Bemerkungen

Es ist wichtig zu wissen, dass im Falle einer Abwesenheit in der Liste der im Voraus aus der Datenbank extrahierten räumlichen Referenzsysteme, die jedoch in der Hauptabfrage verwendet werden, die Bibliothek versuchen wird, das integrierte SRS zu verwenden. Das Abfragebeispiel: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### Siehe auch

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


