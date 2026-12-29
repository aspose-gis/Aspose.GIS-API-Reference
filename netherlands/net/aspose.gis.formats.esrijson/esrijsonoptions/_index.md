---
title: "Klasse EsriJsonOptions"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.EsriJson.EsriJsonOptions class. Driverspecifieke opties voor EsriJson-indeling"
type: docs
weight: 1830
url: /nl/net/aspose.gis.formats.esrijson/esrijsonoptions/
---
## EsriJsonOptions class

Driverspecifieke opties voor het EsriJson-formaat.

```csharp
public class EsriJsonOptions : DriverOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [EsriJsonOptions](esrijsonoptions/)() | Maak een nieuw exemplaar. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bepaalt of een niet-gesloten LinearRing in elke geometrie moet worden gesloten. Standaard is `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bepaalt of er een nieuw punt in het midden van elk segment van de geometrie moet worden toegevoegd. Standaard is `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bepaalt of nabije punten in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bepaalt de afstand voor [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standaard is `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Een tolerantie die wordt gebruikt om kromme geometrieën te lineariseren. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de M-coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.esrijson/esrijsonoptions/nestedpropertiesseparator/) { get; set; } | Haalt op of stelt een string in die wordt gebruikt om componenten van geneste attributen te scheiden. Standaard is "_". |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bepaalt of punten die op hetzelfde segment liggen in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bepaalt de afstand voor [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standaard is `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bepaalt of geometrieën gevalideerd moeten worden wanneer ze aan de laag worden toegevoegd. Als dit is ingesteld op `true`, wordt voor elke geometrie [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aangeroepen wanneer deze aan de laag wordt toegevoegd, en als de validatie mislukt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) is `false`), wordt een [`GisException`](../../aspose.gis/gisexception/) gegooid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bepaalt of transformatie van polygon of multipolygon naar linestring is toegestaan. Standaard is `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de X- en Y-coördinaten wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de Z-coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Zie ook

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.EsriJson](../../aspose.gis.formats.esrijson/)
* assembly [Aspose.GIS](../../)


