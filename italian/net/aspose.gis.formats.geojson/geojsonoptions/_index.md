---
title: "Classe GeoJsonOptions"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.Formats.GeoJson.GeoJsonOptions classe. Opzioni specifiche del driver per il formato GeoJSON"
type: docs
weight: 1900
url: /it/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

Opzioni specifiche del driver per il formato GeoJSON.

```csharp
public class GeoJsonOptions : DriverOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | Indica se esporre gli array JSon di stringhe, interi o reali come stringa. |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | controlla la traduzione degli attributi: sì - ignora tutti gli attributi |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | Genera automaticamente gli ID |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina se chiudere un LinearRing non chiuso in ogni geometria. Il valore predefinito è `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina se aggiungere un nuovo punto al centro di ogni segmento della geometria. Il valore predefinito è `false`. |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | Indica se esporre le date/ora/date-time JSon come stringa. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina se eliminare i punti vicini in ogni geometria. Il valore predefinito è `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distanza per [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Il valore predefinito è `0`. |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | Descrizione a livello di raccolta di feature (per la creazione del layer) |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | controlla la traduzione delle geometrie: sì - avvolgi le geometrie con il tipo GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolleranza da utilizzare per linearizzare le geometrie curve. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata M quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | Nome a livello di raccolta di feature (per la creazione del layer) |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | Ottiene o imposta una stringa usata per separare i componenti degli attributi nidificati. Il valore predefinito è "_". |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | Determina se le Bounding Boxes ('bbox') devono essere lette come attributi con un nome 'bbox_0', 'bbox_1', ecc. Il valore predefinito è `false`. La stringa [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) è usata nei nomi bbox_0, bbox_1,.. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina se eliminare i punti che giacciono sullo stesso segmento in ogni geometria. Il valore predefinito è `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distanza per [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Il valore predefinito è `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina se le geometrie devono essere validate quando vengono aggiunte al layer. Se impostato su `true`, viene chiamato [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) per ogni geometria al momento dell'aggiunta al layer e, se la validazione fallisce ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene sollevata una [`GisException`](../../aspose.gis/gisexception/). |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | Determina se gli oggetti GeoJSON devono includere informazioni sull'intervallo di coordinate per le loro Geometrie. Se impostato su `true`, viene generato un membro "bbox" per ogni geometria (non nulla) quando viene aggiunta al layer. Il valore predefinito è `false`. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina se la trasformazione di poligono o multipoligono in linestring è consentita. Il valore predefinito è `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | Indica se scrivere gli attributi non impostati aggiungendo il valore 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alle coordinate X e Y quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata Z quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Vedi anche

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)


