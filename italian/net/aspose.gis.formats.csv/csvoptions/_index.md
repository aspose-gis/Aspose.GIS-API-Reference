---
title: "Classe CsvOptions"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Formats.Csv.CsvOptions. Opzioni specifiche del driver per il formato CSV"
type: docs
weight: 1700
url: /it/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

Opzioni specifiche del driver per il formato CSV.

```csharp
public class CsvOptions : DriverOptions
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [CsvOptions](csvoptions/)() | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina se chiudere un LinearRing non chiuso in ogni geometria. Il valore predefinito è `false`. |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | Ottiene o imposta il nome della colonna che contiene il valore della coordinata M. Il valore predefinito è `null`. |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | Ottiene o imposta il nome della colonna che contiene il Well-Known Text per rappresentare la geometria. Il valore predefinito è `null`. |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | Ottiene o imposta il nome della colonna che contiene il valore della coordinata X. Il valore predefinito è `null`. |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | Ottiene o imposta il nome della colonna che contiene il valore della coordinata Y. Il valore predefinito è `null`. |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | Ottiene o imposta il nome della colonna che contiene il valore della coordinata Z. Il valore predefinito è `null`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina se aggiungere un nuovo punto al centro di ogni segmento della geometria. Il valore predefinito è `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina se eliminare i punti vicini in ogni geometria. Il valore predefinito è `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distanza per [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Il valore predefinito è `0`. |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | Ottiene o imposta il carattere usato come delimitatore per separare i valori. Il valore predefinito è ','. |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | Ottiene o imposta il carattere usato come escape per le virgolette doppie. Il valore predefinito è '\\"'. |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | Determina se esiste una riga di intestazione con i nomi degli attributi. Il valore predefinito è `true`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolleranza da utilizzare per linearizzare le geometrie curve. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata M quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina se eliminare i punti che giacciono sullo stesso segmento in ogni geometria. Il valore predefinito è `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distanza per [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Il valore predefinito è `0`. |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | Ottiene o imposta il numero di riga basato su zero che sarà la prima durante la lettura dei dati. Il valore predefinito è 0. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina se le geometrie devono essere validate quando vengono aggiunte al layer. Se impostato su `true`, viene chiamato [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) per ogni geometria al momento dell'aggiunta al layer e, se la validazione fallisce ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene sollevata una [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina se la trasformazione di poligono o multipoligono in linestring è consentita. Il valore predefinito è `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alle coordinate X e Y quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../../aspose.gis/precisionmodel/) che verrà applicato alla coordinata Z quando le geometrie vengono aggiunte al [`VectorLayer`](../../aspose.gis/vectorlayer/) o quando vengono lette dal [`VectorLayer`](../../aspose.gis/vectorlayer/). Il valore predefinito è [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Vedi anche

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)


