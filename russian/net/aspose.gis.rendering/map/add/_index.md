---
title: "Map.Add"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Map. Создаёт VectorMapLayer с символизатором по умолчанию и добавляет его на карту. Слои рендерятся в порядке добавления"
type: docs
weight: 110
url: /ru/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Создаёт [`VectorMapLayer`](../../vectormaplayer/) с символизатором по умолчанию и добавляет его на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| layer | VectorLayer | Векторный слой, представляемый с помощью [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` — оставить векторный слой открытым после освобождения объекта [`Map`](../); `false` — освободить слой. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Создаёт и добавляет [`VectorMapLayer`](../../vectormaplayer/) на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| layer | VectorLayer | Векторный слой, представляемый с помощью [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |
| keepOpen | Boolean | `true` — оставить векторный слой открытым после освобождения объекта [`Map`](../); `false` — освободить слой. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Создаёт и добавляет [`VectorMapLayer`](../../vectormaplayer/) на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| layer | VectorLayer | Векторный слой, представляемый с помощью [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |
| labeling | Labeling | Разметка, используемая для подписи объектов в слое. Если `null`, будет использована разметка по умолчанию [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| keepOpen | Boolean | `true` — оставить слой открытым после освобождения объекта [`Map`](../); иначе `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Создаёт и добавляет [`VectorMapLayer`](../../vectormaplayer/) на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| layer | VectorLayer | Векторный слой, представляемый с помощью [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |
| labeling | Labeling | Разметка, используемая для подписи объектов в слое. Если `null`, будет использована разметка по умолчанию [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Указывает значение для исходной пространственной ссылки (layer\sequence), если оно отсутствует. По умолчанию будет использовано **null**. |
| keepOpen | Boolean | `true` — оставить слой открытым после освобождения объекта [`Map`](../); иначе `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Создаёт и добавляет [`VectorMapLayer`](../../vectormaplayer/) на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов, представляемая с помощью [`VectorMapLayer`](../../vectormaplayer/). |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Последовательность объектов равна `null`. |

### См. также

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Создаёт и добавляет [`VectorMapLayer`](../../vectormaplayer/) на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов, представляемая с помощью [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Символизатор для рендеринга. Если `null`, используется символизатор по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Последовательность объектов равна `null`. |

### См. также

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Создаёт и добавляет [`VectorMapLayer`](../../vectormaplayer/) на карту. Слои рендерятся в порядке добавления.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов, представляемая с помощью [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Символизатор, используемый для рендеринга. |
| labeling | Labeling | Разметка, используемая для подписи объектов в слое. Если `null`, будет использована [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Последовательность объектов равна `null`. |

### См. также

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Добавляет слой на карту. Слои отображаются в порядке добавления.

```csharp
public void Add(MapLayer mapLayer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| mapLayer | MapLayer | Слой, который будет добавлен. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Создаёт [`RasterMapLayer`](../../rastermaplayer/) с цветизатором по умолчанию и добавляет его на карту.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| layer | RasterLayer | Векторный слой, представляемый с помощью [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| colorizer | RasterColorizer | Цветизатор, используемый для рендеринга. Если `null`, используется цветизатор по умолчанию. |
| keepOpen | Boolean | `true` — оставить растровый слой открытым после освобождения объекта [`Map`](../); `false` — освободить слой. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


