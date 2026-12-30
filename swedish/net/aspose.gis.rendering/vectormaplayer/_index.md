---
title: "Klass VectorMapLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.VectorMapLayer-klass. Ett lager i Map som representerar vektordata för ett lager"
type: docs
weight: 4450
url: /sv/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Ett lager i [`Map`](../map/) som representerar vektordata för ett lager.

```csharp
public class VectorMapLayer : MapLayer
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Skapar en ny instans med standard‑symbolisator. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Skapar en ny instans med standard‑symbolisator. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Skapar en ny instans med standard‑symbolisator. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Skapar ny instans. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Skapar en ny instans med standard‑symbolisator. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Skapar ny instans. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Skapar ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | Funktionernas sekvens som representeras av detta `VectorMapLayer`. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Anger warp‑alternativ för kartlagret. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Opacitet för lagret. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Symbolisator att använda för att rendera lagrets funktioner. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Frigör resurser. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Importerar stil från Styled Layer Descriptor‑fil som finns på den angivna sökvägen. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Importerar stil från Styled Layer Descriptor‑fil som finns på den angivna sökvägen. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Importerar stil från den angivna Styled Layer Descriptor‑strängen. |

### Se även

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


