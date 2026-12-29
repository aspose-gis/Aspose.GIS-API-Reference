---
title: "Klasse DatabaseDriverOptions"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.DatabaseDriverOptions klasse. Opties voor een DatabaseDriver"
type: docs
weight: 1420
url: /nl/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Opties voor een [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bepaalt of een niet-gesloten LinearRing in elke geometrie moet worden gesloten. Standaard is `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bepaalt of er een nieuw punt in het midden van elk segment van de geometrie moet worden toegevoegd. Standaard is `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bepaalt of nabije punten in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bepaalt afstand voor [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Standaard is `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Een tolerantie die wordt gebruikt om kromme geometrieën te lineariseren. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../precisionmodel/) die wordt toegepast op de M‑coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../vectorlayer/). De standaardwaarde is [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bepaalt of punten die op hetzelfde segment liggen in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bepaalt afstand voor [`SimplifySegments`](../driveroptions/simplifysegments/). Standaard is `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Bepaalt hoe de onbekende geometrieën' SRS voor de database moet worden behandeld wanneer ze aan de laag worden toegevoegd. De standaardwaarde is ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bepaalt of geometrieën gevalideerd moeten worden wanneer ze aan de laag worden toegevoegd. Als dit `true` is, wordt [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aangeroepen voor elke geometrie wanneer deze aan de laag wordt toegevoegd, en als validatie faalt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) is `false`), wordt [`GisException`](../gisexception/) gegooid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bepaalt of transformatie van polygon of multipolygon naar linestring is toegestaan. Standaard is `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../precisionmodel/) die wordt toegepast op X‑ en Y‑coördinaten wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../vectorlayer/). De standaardwaarde is [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../precisionmodel/) die wordt toegepast op de Z‑coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../vectorlayer/). De standaardwaarde is [`Exact`](../precisionmodel/exact/). |

### Zie ook

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


