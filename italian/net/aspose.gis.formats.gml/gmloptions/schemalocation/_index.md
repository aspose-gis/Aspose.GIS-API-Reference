---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà GmlOptions. Elenco di coppie di URI separati da spazi. Il primo URI di ogni coppia è l'URI dello spazio dei nomi, il secondo URI è un percorso allo schema XML dello spazio dei nomi. Se impostato su null GmlDriver proverà a leggere schemaLocation dall'elemento radice del documento. Il valore predefinito è null"
type: docs
weight: 50
url: /it/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

Elenco di coppie di URI separati da spazi. Il primo URI di ogni coppia è l'URI dello spazio dei nomi, il secondo URI è un percorso allo schema XML dello spazio dei nomi. Se impostato su `null`, [`GmlDriver`](../../gmldriver/) proverà a leggere schemaLocation dall'elemento radice del documento. Il valore predefinito è `null`.

```csharp
public string SchemaLocation { get; set; }
```

## Osservazioni

Aspose.GIS utilizza lo schema XML del file GML per creare [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/). Per impostazione predefinita, la posizione dello schema viene estratta dall'attributo schemaLocation. Se non esiste tale attributo o punta a una posizione non valida, Aspose.GIS non riuscirà a leggere il file GML. In questo caso, impostare questa opzione affinché Aspose.GIS possa caricare lo schema.

## Esempi

"http://site.com/namespace http://site.com/schema.xsd"

### Vedi anche

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


