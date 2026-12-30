---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Aspose.GIS för .NET API-referens"
description: "DatabaseQueryDataSourceBuilder metod. Konfigurerar namnet på fältet från vilket geometrin kommer att extraheras"
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Konfigurerar namnet på fältet från vilket geometrin kommer att extraheras.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | String | Namn på geometrifältet. |

### Returvärde

[`DatabaseQueryDataSourceBuilder`](../)

## Anmärkningar

För närvarande stöds binärt format, dvs. på databassidan är metoderna ST_AsBinary, ST_AsWKB, ST_AsEWKB. Och om du använder metoder annat än Extended WKB, som redan innehåller srs-id (srid), bör du använda ett extra fält med srid-information och konfigurera det via [`SridField`](../sridfield/).

### Se även

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


