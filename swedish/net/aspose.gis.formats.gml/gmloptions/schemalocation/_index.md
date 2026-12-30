---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS för .NET API-referens"
description: "GmlOptions egenskap. Blankstegsseparerad lista med URI-par. Första URI:n i varje par är en URI för namnrymden, andra URI:n är en sökväg till XML-schemat för namnrymden. Om den är satt till null kommer GmlDriver att försöka läsa schemaLocation från dokumentets rottag. Standardvärdet är null"
type: docs
weight: 50
url: /sv/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Blankstegsseparerad lista med URI-par. Första URI:n i varje par är en URI för namnrymden, andra URI:n är en sökväg till XML-schemat för namnrymden. Om den är satt till `null`, [`GmlDriver`](../../gmldriver/) kommer att försöka läsa schemaLocation från dokumentets rottag. Standardvärdet är `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Anmärkningar

Aspose.GIS använder XML-schemat för GML-filen för att skapa [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Som standard extraheras schemalokationen från schemaLocation-attributet. Om ett sådant attribut saknas eller pekar på en ogiltig plats, kommer Aspose.GIS att misslyckas med att läsa GML-filen. I så fall - sätt detta alternativ så att Aspose.GIS kan ladda schemat.

## Exempel

"http://site.com/namespace http://site.com/schema.xsd"

### Se även

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


