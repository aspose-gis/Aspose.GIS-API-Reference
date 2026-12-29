---
title: "Klasse TopoJsonOptions"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.TopoJson.TopoJsonOptions‑klasse. Driver‑specifieke opties voor het TopoJSON‑formaat"
type: docs
weight: 2370
url: /nl/net/aspose.gis.formats.topojson/topojsonoptions/
---
## TopoJsonOptions class

Driverspecifieke opties voor het TopoJSON-formaat.

```csharp
public class TopoJsonOptions : DriverOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [TopoJsonOptions](topojsonoptions/)() | Maak een nieuw exemplaar. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bepaalt of een niet-gesloten LinearRing in elke geometrie moet worden gesloten. Standaard is `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bepaalt of er een nieuw punt in het midden van elk segment van de geometrie moet worden toegevoegd. Standaard is `false`. |
| [DefaultObjectName](../../aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/) { get; set; } | Naam van het object waarin features standaard worden geplaatst. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bepaalt of nabije punten in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bepaalt de afstand voor [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standaard is `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Een tolerantie die wordt gebruikt om kromme geometrieën te lineariseren. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de M-coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.topojson/topojsonoptions/nestedpropertiesseparator/) { get; set; } | Haalt op of stelt een string in die wordt gebruikt om componenten van geneste attributen te scheiden. Standaard is "_". |
| [ObjectNameAttribute](../../aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/) { get; set; } | Naam van het attribuut dat de naam weergeeft van het object dat een feature bevat. |
| [QuantizationNumber](../../aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/) { get; set; } | Specificeert het kwantisatienummer dat gebruikt wordt om coördinaten te kwantiseren en boogsegmenten delta‑gecodeerd in de uitvoer‑TopoJSON. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bepaalt of punten die op hetzelfde segment liggen in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bepaalt de afstand voor [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standaard is `0`. |
| [Transform](../../aspose.gis.formats.topojson/topojsonoptions/transform/) { get; set; } | Specificeert het transformatie‑object dat gebruikt wordt om coördinaten te kwantiseren en boogsegmenten delta‑gecodeerd in de uitvoer‑TopoJSON. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bepaalt of geometrieën gevalideerd moeten worden wanneer ze aan de laag worden toegevoegd. Als dit is ingesteld op `true`, wordt voor elke geometrie [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aangeroepen wanneer deze aan de laag wordt toegevoegd, en als de validatie mislukt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) is `false`), wordt een [`GisException`](../../aspose.gis/gisexception/) gegooid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bepaalt of transformatie van polygon of multipolygon naar linestring is toegestaan. Standaard is `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de X- en Y-coördinaten wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de Z-coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Zie ook

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.TopoJson](../../aspose.gis.formats.topojson/)
* assembly [Aspose.GIS](../../)


