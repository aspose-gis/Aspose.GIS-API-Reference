---
title: "Sınıf VectorMapLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Rendering.VectorMapLayer sınıfı. Harita içinde bir vektör katman verisini temsil eden bir katman."
type: docs
weight: 4450
url: /tr/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

[`Map`](../map/) içinde bir vektör katman verisini temsil eden bir katman.

```csharp
public class VectorMapLayer : MapLayer
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Varsayılan sembolleyici ile yeni bir örnek oluşturur. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Varsayılan sembolleyici ile yeni bir örnek oluşturur. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Varsayılan sembolleyici ile yeni bir örnek oluşturur. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Yeni bir örnek oluşturur. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Varsayılan sembolleyici ile yeni bir örnek oluşturur. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Yeni bir örnek oluşturur. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Yeni bir örnek oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | Bu `VectorMapLayer` tarafından temsil edilen özellikler dizisi. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Harita katmanının warp seçeneklerini belirtir. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Katmanın opaklığı. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Katmanın özelliklerini render etmek için kullanılacak sembolleyici. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Kaynakları serbest bırakır. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Belirtilen yoldaki Styled Layer Descriptor dosyasından stili içe aktarır. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Belirtilen yoldaki Styled Layer Descriptor dosyasından stili içe aktarır. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Belirtilen Styled Layer Descriptor dizesinden stili içe aktarır. |

### Ayrıca Bakınız

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


