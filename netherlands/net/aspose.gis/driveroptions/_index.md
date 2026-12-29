---
title: "Klasse DriverOptions"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.DriverOptions klasse. Opties voor een driver"
type: docs
weight: 1450
url: /nl/net/aspose.gis/driveroptions/
---
## DriverOptions class

Opties voor een [`Driver`](../driver/).

```csharp
public abstract class DriverOptions
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bepaalt of een niet-gesloten LinearRing in elke geometrie moet worden gesloten. Standaard is `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bepaalt of er een nieuw punt in het midden van elk segment van de geometrie moet worden toegevoegd. Standaard is `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bepaalt of nabije punten in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bepaalt de afstand voor [`DeleteNearPoints`](./deletenearpoints/). Standaard is `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Een tolerantie die wordt gebruikt om kromme geometrieën te lineariseren. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../precisionmodel/) die wordt toegepast op de M‑coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../vectorlayer/). De standaardwaarde is [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bepaalt of punten die op hetzelfde segment liggen in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bepaalt de afstand voor [`SimplifySegments`](./simplifysegments/). Standaard is `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bepaalt of geometrieën gevalideerd moeten worden wanneer ze aan de laag worden toegevoegd. Als dit `true` is, wordt [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aangeroepen voor elke geometrie wanneer deze aan de laag wordt toegevoegd, en als validatie faalt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) is `false`), wordt [`GisException`](../gisexception/) gegooid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bepaalt of transformatie van polygon of multipolygon naar linestring is toegestaan. Standaard is `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../precisionmodel/) die wordt toegepast op X‑ en Y‑coördinaten wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../vectorlayer/). De standaardwaarde is [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../precisionmodel/) die wordt toegepast op de Z‑coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../vectorlayer/). De standaardwaarde is [`Exact`](../precisionmodel/exact/). |

### Zie ook

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


