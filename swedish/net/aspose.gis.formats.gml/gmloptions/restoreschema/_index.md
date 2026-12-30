---
title: "GmlOptions.RestoreSchema"
second_title: "Aspose.GIS för .NET API-referens"
description: "GmlOptions egenskap. Bestämmer om Aspose.GIS får tolka attribut i en Gml-fil där ett XML-schema saknas eller inte kan laddas. Om den är satt till true kräver inte Aspose.GIS-läsaren närvaron av ett XML-schema. Standardvärdet är false"
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Bestämmer om Aspose.GIS får tolka attribut i en Gml-fil där ett XML-schema saknas eller inte kan laddas. Om den är `true` kräver inte Aspose.GIS-läsaren närvaron av ett XML-schema. Standard är `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Anmärkningar

Drivrutinen försöker automatiskt tolka feature-klasserna och deras associerade egenskaper genom att skanna filen och leta efter “kända” objekt för att bestämma strukturen. Även om detta tillvägagångssätt är felbenäget, har det fördelen att fungera för GML-filer även om det associerade XML-schemat har gått förlorat eller inte kan laddas från Internet.

### Se även

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


