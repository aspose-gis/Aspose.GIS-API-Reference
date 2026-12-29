---
title: "Classe VectorMapLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.Rendering.VectorMapLayer class. Un layer all'interno di Map che rappresenta i dati di un layer vettoriale."
type: docs
weight: 4450
url: /it/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Un layer all'interno di [`Map`](../map/) che rappresenta i dati di un layer vettoriale.

```csharp
public class VectorMapLayer : MapLayer
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Crea una nuova istanza con simbolizzatore predefinito. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Crea una nuova istanza con simbolizzatore predefinito. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Crea una nuova istanza con simbolizzatore predefinito. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Crea una nuova istanza. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Crea una nuova istanza con simbolizzatore predefinito. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Crea una nuova istanza. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | La sequenza di feature rappresentata da questo `VectorMapLayer`. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Specifica le opzioni di warp del layer della mappa. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Opacità del livello. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Simbolizzatore da utilizzare per renderizzare le feature del layer. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Rilascia le risorse. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Importa lo stile da un file Styled Layer Descriptor situato al percorso specificato. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Importa lo stile da un file Styled Layer Descriptor situato al percorso specificato. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Importa lo stile dalla stringa Styled Layer Descriptor specificata. |

### Vedi anche

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


