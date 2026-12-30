---
title: "Gränssnitt IFromDefinitionDataSource"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource‑gränssnitt. Ger möjlighet att läsa geospatial data från databasen via LINQ och uppdatera dem"
type: docs
weight: 1770
url: /sv/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Ger möjligheten att läsa geospatiala data från databasen via LINQ och uppdatera dem.

```csharp
public interface IFromDefinitionDataSource
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Egenskap som returnerar ett objekt som implementerar ett IQueryable och möjliggör LINQ‑frågor mot en databas. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Tillåter att skapa ett tomt lager. Detta kan vara användbart när man bara lägger till en ny post i databasen. Men senare kan lagret användas för att redigera nyss tillagda poster. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Tillåter att spara förändringen som ackumulerats i det senaste extraherade lagret. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Obligatorisk konfiguration, aktuell anslutning. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Inte en obligatorisk inställning, för fall då det är nödvändigt att utföra en uppsättning operationer inom en transaktion. |

### Se även

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


