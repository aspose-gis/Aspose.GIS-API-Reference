---
title: "GmlOptions.LoadSchemasFromInternet"
second_title: "Aspose.GIS för .NET API-referens"
description: "GmlOptions egenskap. Bestämmer om Aspose.GIS får ladda XML-schema från Internet. Om den är satt till false kommer scheman med absoluta URI:er som inte börjar med file// inte att laddas. Standardvärdet är false"
type: docs
weight: 20
url: /sv/net/aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/
---
## GmlOptions.LoadSchemasFromInternet property

Bestämmer om Aspose.GIS får ladda XML-schema från Internet. Om den är `false` kommer scheman med absoluta URI:er som inte börjar med 'file://' inte att laddas. Standard är `false`.

```csharp
public bool LoadSchemasFromInternet { get; set; }
```

## Anmärkningar

Aspose.GIS använder XML-schemat för GML-filen för att skapa [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). XML-schemafiler kan distribueras tillsammans med GML-filer eller finnas på Internet. I det första fallet måste du sätta detta alternativ till `true` för att tillåta Aspose.GIS att ladda XML-schema.

### Se även

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


