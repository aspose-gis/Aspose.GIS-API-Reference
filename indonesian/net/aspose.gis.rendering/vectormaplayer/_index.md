---
title: "Kelas VectorMapLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Rendering.VectorMapLayer. Sebuah lapisan di dalam Map yang mewakili data lapisan vektor."
type: docs
weight: 4450
url: /id/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Sebuah lapisan di dalam [`Map`](../map/) yang mewakili data lapisan vektor.

```csharp
public class VectorMapLayer : MapLayer
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Membuat instance baru dengan simbolizer default. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Membuat instance baru dengan simbolizer default. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Membuat instance baru dengan simbolizer default. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Membuat instance baru. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Membuat instance baru dengan simbolizer default. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Membuat instance baru. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Membuat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | Urutan fitur yang diwakili oleh `VectorMapLayer` ini. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Menentukan opsi warp lapisan peta. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Opasitas lapisan. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Simbolizer yang digunakan untuk merender fitur-fitur lapisan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Membuang sumber daya. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Mengimpor gaya dari file Styled Layer Descriptor yang terletak pada jalur yang ditentukan. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Mengimpor gaya dari file Styled Layer Descriptor yang terletak pada jalur yang ditentukan. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Mengimpor gaya dari string Styled Layer Descriptor yang ditentukan. |

### Lihat Juga

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


