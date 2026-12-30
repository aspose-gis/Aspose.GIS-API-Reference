---
title: "Klass DatabaseQueryDataSourceBuilder"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.Database.DatabaseQueryDataSourceBuilder-klass. Ger möjlighet att konfigurera en fråga till databasen för att extrahera geografisk information."
type: docs
weight: 1750
url: /sv/net/aspose.gis.formats.database/databasequerydatasourcebuilder/
---
## DatabaseQueryDataSourceBuilder class

Tillhandahåller möjligheten att konfigurera en fråga till databasen för att extrahera geografisk information.

```csharp
public class DatabaseQueryDataSourceBuilder
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AddAttribute](../../aspose.gis.formats.database/databasequerydatasourcebuilder/addattribute/#addattribute)(string, AttributeDataType) | Konfigurerar namnet på fältet som kommer att innehålla information för egenskapsattributet. |
| [AddAttribute](../../aspose.gis.formats.database/databasequerydatasourcebuilder/addattribute/#addattribute_1)(string, AttributeDataType, DbType) | Konfigurerar namnet på fältet som kommer att innehålla information för egenskapsattributet. |
| [AsTrackableForChanges](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/)(string, string, bool, string) | Konfigurera det resulterande lagret för att spåra ändringar och skapa en datakälla för att synkronisera de gjorda ändringarna. |
| [Build](../../aspose.gis.formats.database/databasequerydatasourcebuilder/build/)() | Metoden hämtar en implementation av [`IDatabaseDataSource`](../idatabasedatasource/) |
| [GeometryField](../../aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/)(string) | Konfigurerar namnet på fältet från vilket geometrin kommer att extraheras. |
| [SridField](../../aspose.gis.formats.database/databasequerydatasourcebuilder/sridfield/)(string) | Konfigurering av namnet på frågefältet som kommer att innehålla identifieraren för det rumsliga referenssystemet (srid). |
| [UseExternalSrsFromQuery](../../aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/)(string) | Tillåter dig att konfigurera datakällan för att använda tredjepartsdata för rumsliga referenssystem, och kringgå de förinstallerade data i Aspose.GIS-biblioteket. |

### Se även

* namespace [Aspose.Gis.Formats.Database](../../aspose.gis.formats.database/)
* assembly [Aspose.GIS](../../)


