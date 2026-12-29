---
title: "Klasse VectorMapLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.VectorMapLayer Klasse. Eine Ebene innerhalb der Karte, die Vektordaten darstellt."
type: docs
weight: 4450
url: /de/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Eine Ebene innerhalb von [`Map`](../map/), die Vektordaten darstellt.

```csharp
public class VectorMapLayer : MapLayer
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Erstellt eine neue Instanz mit Standard-Symbolisierer. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Erstellt eine neue Instanz mit Standard-Symbolisierer. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Erstellt eine neue Instanz mit Standard-Symbolisierer. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Erstellt eine neue Instanz. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Erstellt eine neue Instanz mit Standard-Symbolisierer. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Erstellt eine neue Instanz. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Erstellt eine neue Instanz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | Die Feature-Sequenz, die von diesem `VectorMapLayer` dargestellt wird. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Gibt die Warp-Optionen der Kartenebene an. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Deckkraft der Ebene. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Symbolisierer, der zum Rendern der Features der Ebene verwendet wird. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Gibt Ressourcen frei. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Importiert den Stil aus einer Styled-Layer-Descriptor-Datei, die sich am angegebenen Pfad befindet. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Importiert den Stil aus einer Styled-Layer-Descriptor-Datei, die sich am angegebenen Pfad befindet. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Importiert den Stil aus dem angegebenen Styled-Layer-Descriptor-String. |

### Siehe auch

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


