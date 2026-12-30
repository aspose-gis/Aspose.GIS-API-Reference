---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbOptions egenskap. Namn på objekt-ID-fältet"
type: docs
weight: 90
url: /sv/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

Namn på objekt-ID-fältet.

```csharp
public string ObjectIdFieldName { get; set; }
```

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Värdet är inte ett giltigt fältnamn. Ett giltigt fältnamn måste: Inte vara `null` och inte vara tomt, börja med en latinsk bokstav eller understreck, samt endast innehålla latinska bokstäver, siffror eller understreck. |

## Anmärkningar

Detta är ett skapandealternativ och påverkar inte läsning och redigering. Definierar namnet på objekt-ID-fältet (kolumnen). Standard är "OBJECTID". Om någon attribut i [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) har namn som är lika med värdet för denna egenskap, kommer detta attribut att bytas namn.

### Se även

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


