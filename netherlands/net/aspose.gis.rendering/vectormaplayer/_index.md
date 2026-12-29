---
title: "Klasse VectorMapLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.VectorMapLayer klasse. Een laag binnen Map die vectorlaaggegevens vertegenwoordigt"
type: docs
weight: 4450
url: /nl/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Een laag binnen [`Map`](../map/) die vectorlaaggegevens vertegenwoordigt.

```csharp
public class VectorMapLayer : MapLayer
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Maakt een nieuw exemplaar aan met standaard symbolizer. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Maakt een nieuw exemplaar aan met standaard symbolizer. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Maakt een nieuw exemplaar aan met standaard symbolizer. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Maakt een nieuwe instantie. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Maakt een nieuw exemplaar aan met standaard symbolizer. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Maakt een nieuwe instantie. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Maakt een nieuwe instantie. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | De features-reeks die door deze `VectorMapLayer` wordt gerepresenteerd. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Specificeert warp-opties van de kaartlaag. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Doorzichtigheid van de laag. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Symbolizer die gebruikt wordt om features van de laag te renderen. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Vrijgeeft bronnen. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Importeert stijl vanuit Styled Layer Descriptor-bestand op het opgegeven pad. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Importeert stijl vanuit Styled Layer Descriptor-bestand op het opgegeven pad. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Importeert stijl vanuit de opgegeven Styled Layer Descriptor-tekenreeks. |

### Zie ook

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


