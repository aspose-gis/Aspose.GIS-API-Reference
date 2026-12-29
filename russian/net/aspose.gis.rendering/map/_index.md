---
title: "Класс Map"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.Map. Map — это набор слоёв, которые могут быть отрисованы друг над другом с помощью Renderer"
type: docs
weight: 4170
url: /ru/net/aspose.gis.rendering/map/
---
## Map class

Map — это набор слоёв, которые могут быть отрисованы друг над другом через [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Map](map/#constructor)() | Создаёт новый экземпляр класса `Map`. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Создаёт новый экземпляр класса `Map`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Цвет фона карты. По умолчанию — Transparent. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Возвращает количество слоёв в карте. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Указывает границы карты для отрисовки. Если установлено `null`, область вычисляется во время отрисовки, чтобы включить все геометрии во всех слоях. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Визуальная высота карты. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Возвращает слой по указанному индексу. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Указывает отступ, добавляемый к области. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Разрешение, используемое для отрисовки этой карты и преобразования между [`Measurement`](../measurement/). По умолчанию — 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) карты. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Визуальная ширина карты. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Создаёт и добавляет [`VectorMapLayer`](../vectormaplayer/) на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Добавляет слой на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Создаёт и добавляет [`VectorMapLayer`](../vectormaplayer/) на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Создаёт [`VectorMapLayer`](../vectormaplayer/) с символизатором по умолчанию и добавляет его на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Создаёт и добавляет [`VectorMapLayer`](../vectormaplayer/) на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Создаёт [`RasterMapLayer`](../rastermaplayer/) с колоризатором по умолчанию и добавляет его на карту. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Создаёт и добавляет [`VectorMapLayer`](../vectormaplayer/) на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Создаёт и добавляет [`VectorMapLayer`](../vectormaplayer/) на карту. Слои отображаются в порядке добавления. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Создаёт и добавляет [`VectorMapLayer`](../vectormaplayer/) на карту. Слои отображаются в порядке добавления. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Освобождает ресурсы. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Возвращает перечислитель, который перебирает слои на карте. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Отрисовывает карту в файл. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Отрисовывает карту в файл. |

### См. также

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


