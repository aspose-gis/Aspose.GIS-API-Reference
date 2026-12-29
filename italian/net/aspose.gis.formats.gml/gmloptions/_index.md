---
title: "Classe GmlOptions"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Formats.Gml.GmlOptions. Opzioni specifiche del driver per il formato GML"
type: docs
weight: 1960
url: /it/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

Opzioni specifiche del driver per il formato GML.

```csharp
public class GmlOptions : DriverOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GmlOptions](gmloptions/)() | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina se chiudere un LinearRing non chiuso in ogni geometria. Il valore predefinito è `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina se aggiungere un nuovo punto al centro di ogni segmento della geometria. Il valore predefinito è `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina se eliminare i punti vicini in ogni geometria. Il valore predefinito è `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distanza per [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Il valore predefinito è `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolleranza da utilizzare per linearizzare le geometrie curve. |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Determina se Aspose.GIS può caricare lo schema XML da Internet. Se impostato su `false`, gli schemi con URI assoluti che non iniziano con 'file://' non verranno caricati. Il valore predefinito è `false`. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata M quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | Ottiene o imposta una stringa usata per separare i componenti degli attributi nidificati. Il valore predefinito è "_". |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | Determina se Aspose.GIS può analizzare gli attributi in un file Gml in cui lo schema XML è mancante o non può essere caricato. Se impostato su `true`, il lettore Aspose.GIS non richiede la presenza di uno schema XML. Il valore predefinito è `false`. |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | Elenco di coppie di URI separati da spazi. Il primo URI di ogni coppia è l'URI dello spazio dei nomi, il secondo URI è un percorso allo schema XML dello spazio dei nomi. Se impostato su `null`, [`GmlDriver`](../gmldriver/) proverà a leggere schemaLocation dall'elemento radice del documento. Il valore predefinito è `null`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina se eliminare i punti che giacciono sullo stesso segmento in ogni geometria. Il valore predefinito è `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distanza per [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Il valore predefinito è `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina se le geometrie devono essere validate quando vengono aggiunte al layer. Se impostato su `true`, viene chiamato [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) per ogni geometria al momento dell'aggiunta al layer e, se la validazione fallisce ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene sollevata una [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina se la trasformazione di poligono o multipoligono in linestring è consentita. Il valore predefinito è `false`. |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | Un [`XmlResolver`](./xmlresolver/) usato per risolvere risorse esterne. Il valore predefinito è XmlUrlResolver. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alle coordinate X e Y quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata Z quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Vedi anche

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


