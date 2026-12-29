---
title: "Klasse GmlOptions"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.Gml.GmlOptions klasse. Driverspecifieke opties voor het GML‑formaat"
type: docs
weight: 1960
url: /nl/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

Driverspecifieke opties voor het GML-formaat.

```csharp
public class GmlOptions : DriverOptions
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [GmlOptions](gmloptions/)() | Maak een nieuw exemplaar. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bepaalt of een niet-gesloten LinearRing in elke geometrie moet worden gesloten. Standaard is `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bepaalt of er een nieuw punt in het midden van elk segment van de geometrie moet worden toegevoegd. Standaard is `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bepaalt of nabije punten in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bepaalt de afstand voor [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standaard is `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Een tolerantie die wordt gebruikt om kromme geometrieën te lineariseren. |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Bepaalt of Aspose.GIS XML‑schema's van internet mag laden. Indien ingesteld op `false`, worden schema's met absolute URI's die niet beginnen met 'file://' niet geladen. Standaard is `false`. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de M-coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | Haalt op of stelt een string in die wordt gebruikt om componenten van geneste attributen te scheiden. Standaard is "_". |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | Bepaalt of Aspose.GIS attributen in een Gml‑bestand mag parseren waarin een XML‑schema ontbreekt of niet kan worden geladen. Indien ingesteld op `true`, vereist de Aspose.GIS‑lezer de aanwezigheid van een XML‑schema niet. Standaard is `false`. |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | Spatie‑gescheiden lijst van URI‑paren. De eerste URI in elk paar is een URI van de naamruimte, de tweede URI is een pad naar het XML‑schema van de naamruimte. Indien ingesteld op `null`, zal [`GmlDriver`](../gmldriver/) proberen schemaLocation uit het root‑element van het document te lezen. Standaard is `null`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bepaalt of punten die op hetzelfde segment liggen in elke geometrie moeten worden verwijderd. Standaard is `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bepaalt de afstand voor [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standaard is `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bepaalt of geometrieën gevalideerd moeten worden wanneer ze aan de laag worden toegevoegd. Als dit is ingesteld op `true`, wordt voor elke geometrie [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aangeroepen wanneer deze aan de laag wordt toegevoegd, en als de validatie mislukt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) is `false`), wordt een [`GisException`](../../aspose.gis/gisexception/) gegooid. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bepaalt of transformatie van polygon of multipolygon naar linestring is toegestaan. Standaard is `false`. |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | Een [`XmlResolver`](./xmlresolver/) die wordt gebruikt om externe bronnen op te lossen. Standaard is XmlUrlResolver. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de X- en Y-coördinaten wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Een [`PrecisionModel`](../../aspose.gis/precisionmodel/) die wordt toegepast op de Z-coördinaat wanneer geometrieën worden toegevoegd aan de [`VectorLayer`](../../aspose.gis/vectorlayer/) of wanneer ze worden gelezen uit de [`VectorLayer`](../../aspose.gis/vectorlayer/). De standaardwaarde is [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Zie ook

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


