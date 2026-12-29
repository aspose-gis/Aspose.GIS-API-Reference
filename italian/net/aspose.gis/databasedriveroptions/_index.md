---
title: "Classe DatabaseDriverOptions"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.DatabaseDriverOptions class. Opzioni per un DatabaseDriver"
type: docs
weight: 1420
url: /it/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Opzioni per un [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Determina se chiudere un LinearRing non chiuso in ogni geometria. Il valore predefinito è `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Determina se aggiungere un nuovo punto al centro di ogni segmento della geometria. Il valore predefinito è `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Determina se eliminare i punti vicini in ogni geometria. Il valore predefinito è `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Determina la distanza per [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Il valore predefinito è `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Una tolleranza da utilizzare per linearizzare le geometrie curve. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) che verrà applicato alla coordinata M quando le geometrie vengono aggiunte al [`VectorLayer`](../vectorlayer/) o quando vengono lette dal [`VectorLayer`](../vectorlayer/). Il valore predefinito è [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Determina se eliminare i punti che giacciono sullo stesso segmento in ogni geometria. Il valore predefinito è `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Determina la distanza per [`SimplifySegments`](../driveroptions/simplifysegments/). Il valore predefinito è `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Determina come il SRS delle geometrie sconosciute per il database debba essere gestito quando vengono aggiunte al livello. Il valore predefinito è ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Determina se le geometrie devono essere validate quando vengono aggiunte al livello. Se impostato su `true`, viene chiamato [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) per ogni geometria quando viene aggiunta al livello, e se la validazione fallisce ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) è `false`), viene sollevata una [`GisException`](../gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Determina se la trasformazione di poligono o multipoligono in linestring è consentita. Il valore predefinito è `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) che verrà applicato alle coordinate X e Y quando le geometrie vengono aggiunte al [`VectorLayer`](../vectorlayer/) o quando vengono lette dal [`VectorLayer`](../vectorlayer/). Il valore predefinito è [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Un [`PrecisionModel`](../precisionmodel/) che verrà applicato alla coordinata Z quando le geometrie vengono aggiunte al [`VectorLayer`](../vectorlayer/) o quando vengono lette dal [`VectorLayer`](../vectorlayer/). Il valore predefinito è [`Exact`](../precisionmodel/exact/). |

### Vedi anche

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


