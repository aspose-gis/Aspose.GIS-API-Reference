---
title: "Класс VectorMapLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.VectorMapLayer. Слой внутри карты, представляющий данные векторного слоя."
type: docs
weight: 4450
url: /ru/net/aspose.gis.rendering/vectormaplayer/
---
## VectorMapLayer class

Слой внутри [`Map`](../map/), представляющий данные векторного слоя.

```csharp
public class VectorMapLayer : MapLayer
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [VectorMapLayer](vectormaplayer/#constructor)(FeaturesSequence) | Создаёт новый экземпляр с символизатором по умолчанию. |
| [VectorMapLayer](vectormaplayer/#constructor_1)(FeaturesSequence, VectorSymbolizer) | Создаёт новый экземпляр с символизатором по умолчанию. |
| [VectorMapLayer](vectormaplayer/#constructor_6)(VectorLayer, bool) | Создаёт новый экземпляр с символизатором по умолчанию. |
| [VectorMapLayer](vectormaplayer/#constructor_5)(VectorLayer, VectorSymbolizer, bool) | Создаёт новый экземпляр. |
| [VectorMapLayer](vectormaplayer/#constructor_2)(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) | Создаёт новый экземпляр с символизатором по умолчанию. |
| [VectorMapLayer](vectormaplayer/#constructor_4)(VectorLayer, VectorSymbolizer, Labeling, bool) | Создаёт новый экземпляр. |
| [VectorMapLayer](vectormaplayer/#constructor_3)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Создаёт новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FeaturesSequence](../../aspose.gis.rendering/vectormaplayer/featuressequence/) { get; } | Последовательность объектов, представляемая этим `VectorMapLayer`. |
| [Labeling](../../aspose.gis.rendering/vectormaplayer/labeling/) { get; set; } | Указывает параметры деформации слоя карты. |
| [Opacity](../../aspose.gis.rendering/maplayer/opacity/) { get; set; } | Непрозрачность слоя. |
| [Symbolizer](../../aspose.gis.rendering/vectormaplayer/symbolizer/) { get; set; } | Символизатор, используемый для отрисовки объектов слоя. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Dispose](../../aspose.gis.rendering/vectormaplayer/dispose/)() | Освобождает ресурсы. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld)(AbstractPath, SldImportOptions) | Импортирует стиль из файла Styled Layer Descriptor, расположенного по указанному пути. |
| [ImportSld](../../aspose.gis.rendering/vectormaplayer/importsld/#importsld_1)(string, SldImportOptions) | Импортирует стиль из файла Styled Layer Descriptor, расположенного по указанному пути. |
| [ImportSldFromString](../../aspose.gis.rendering/vectormaplayer/importsldfromstring/)(string, SldImportOptions) | Импортирует стиль из указанной строки Styled Layer Descriptor. |

### См. также

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


