---
title: "FileGdbOptions.GeometryFieldName"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbOptions egenskap. Namn på geometrifältet"
type: docs
weight: 50
url: /sv/net/aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/
---
## FileGdbOptions.GeometryFieldName property

Namn på geometrifältet.

```csharp
public string GeometryFieldName { get; set; }
```

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Värdet är inte ett giltigt fältnamn. Ett giltigt fältnamn måste: Inte vara `null` och inte vara tomt, börja med en latinsk bokstav eller understreck, samt endast innehålla latinska bokstäver, siffror eller understreck. |

## Anmärkningar

Detta är ett skapandealternativ och påverkar inte läsning och redigering. Definierar namnet på geometrifältet (kolumnen). Standard är "SHAPE". Om någon attribut i [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) har namn som är lika med värdet för denna egenskap, kommer detta attribut att bytas namn.

### Se även

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


