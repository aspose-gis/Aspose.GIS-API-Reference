---
title: "Classe MapInfoTabOptions"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Formats.MapInfoTab.MapInfoTabOptions. Opzioni specifiche del driver per il formato MapInfo Tab"
type: docs
weight: 2250
url: /it/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/
---
## MapInfoTabOptions class

Opzioni specifiche del driver per il formato MapInfo Tab.

```csharp
public class MapInfoTabOptions : DriverOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [MapInfoTabOptions](mapinfotaboptions/)() | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BlockSize](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/blocksize/) { get; set; } | Dimensione del blocco per i file '*.map' (multipli di 512). Il valore predefinito è 16384. Valori validi: da 512 a 32256. |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina se chiudere un LinearRing non chiuso in ogni geometria. Il valore predefinito è `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina se aggiungere un nuovo punto al centro di ogni segmento della geometria. Il valore predefinito è `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina se eliminare i punti vicini in ogni geometria. Il valore predefinito è `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distanza per [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Il valore predefinito è `0`. |
| [IsIgnoreWrongData](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/isignorewrongdata/) { get; set; } | Determina se lanciare un'eccezione durante il lavoro con dati errati o impostare valori predefiniti per essi |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolleranza da utilizzare per linearizzare le geometrie curve. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata M quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina se eliminare i punti che giacciono sullo stesso segmento in ogni geometria. Il valore predefinito è `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distanza per [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Il valore predefinito è `0`. |
| [TextStringAttribute](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/) { get; set; } | Specifica il nome dell'attributo che rappresenta il testo dell'oggetto grafico 'Text'. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina se le geometrie devono essere validate quando vengono aggiunte al layer. Se impostato su `true`, viene chiamato [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) per ogni geometria al momento dell'aggiunta al layer e, se la validazione fallisce ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene sollevata una [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina se la trasformazione di poligono o multipoligono in linestring è consentita. Il valore predefinito è `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alle coordinate X e Y quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata Z quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Vedi anche

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../aspose.gis.formats.mapinfotab/)
* assembly [Aspose.GIS](../../)


