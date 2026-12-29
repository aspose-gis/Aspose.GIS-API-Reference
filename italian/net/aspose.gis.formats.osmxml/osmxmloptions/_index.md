---
title: "Classe OsmXmlOptions"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Formats.OsmXml.OsmXmlOptions. Opzioni specifiche del driver per il formato OSM XML"
type: docs
weight: 2270
url: /it/net/aspose.gis.formats.osmxml/osmxmloptions/
---
## OsmXmlOptions class

Opzioni specifiche del driver per il formato OSM XML.

```csharp
public class OsmXmlOptions : DriverOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [OsmXmlOptions](osmxmloptions/)() | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina se chiudere un LinearRing non chiuso in ogni geometria. Il valore predefinito è `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina se aggiungere un nuovo punto al centro di ogni segmento della geometria. Il valore predefinito è `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina se eliminare i punti vicini in ogni geometria. Il valore predefinito è `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distanza per [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Il valore predefinito è `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolleranza da utilizzare per linearizzare le geometrie curve. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata M quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ReportAllNodes](../../aspose.gis.formats.osmxml/osmxmloptions/reportallnodes/) { get; set; } | Riporta tutti i nodi come feature, anche se non hanno tag significativi. |
| [ReportAllWays](../../aspose.gis.formats.osmxml/osmxmloptions/reportallways/) { get; set; } | Riporta tutti i percorsi come feature, anche se non hanno tag significativi o non hanno nodi. |
| [ReportCommonAttributes](../../aspose.gis.formats.osmxml/osmxmloptions/reportcommonattributes/) { get; set; } | Riporta gli attributi OSM comuni: visible, version, changeset, timestamp, user e uid. Gli attributi comuni saranno riportati come attributi delle feature con il prefisso \"osm_\", ad es. osm_user, osm_timestamp, ecc. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina se eliminare i punti che giacciono sullo stesso segmento in ogni geometria. Il valore predefinito è `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distanza per [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Il valore predefinito è `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina se le geometrie devono essere validate quando vengono aggiunte al layer. Se impostato su `true`, viene chiamato [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) per ogni geometria al momento dell'aggiunta al layer e, se la validazione fallisce ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene sollevata una [`GisException`](../../aspose.gis/gisexception/). |
| [WriteCommonAttributes](../../aspose.gis.formats.osmxml/osmxmloptions/writecommonattributes/) { get; set; } | Scrivi gli attributi OSM comuni: visible, version, changeset, timestamp, user e uid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina se la trasformazione di poligono o multipoligono in linestring è consentita. Il valore predefinito è `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alle coordinate X e Y quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata Z quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Vedi anche

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.OsmXml](../../aspose.gis.formats.osmxml/)
* assembly [Aspose.GIS](../../)


