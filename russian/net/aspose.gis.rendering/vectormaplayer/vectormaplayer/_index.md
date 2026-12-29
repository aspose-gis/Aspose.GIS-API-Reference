---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Конструктор VectorMapLayer. Создаёт новый экземпляр с символизатором по умолчанию"
type: docs
weight: 10
url: /ru/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Создаёт новый экземпляр с символизатором по умолчанию.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Создаёт новый экземпляр с символизатором по умолчанию.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов. |
| symbolizer | VectorSymbolizer | Символизатор, используемый для отрисовки слоя. Если `null`, будет использован символизатор по умолчанию. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Создаёт новый экземпляр с символизатором по умолчанию.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов. |
| symbolizer | VectorSymbolizer | Символизатор, используемый для отрисовки слоя. Если `null`, будет использован символизатор по умолчанию. |
| labeling | Labeling | Разметка, используемая для подписи объектов в слое. Если `null`, будет использована разметка по умолчанию [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Указывает значение для исходной пространственной ссылки (layer\sequence), если оно отсутствует. По умолчанию будет использовано **null**. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Создаёт новый экземпляр с символизатором по умолчанию.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | VectorLayer | Векторный слой. |
| keepOpen | Boolean | `true` — оставлять слой открытым после того, как объект [`VectorMapLayer`](../) будет освобождён; иначе `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Создаёт новый экземпляр.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | VectorLayer | Векторный слой. |
| symbolizer | VectorSymbolizer | Символизатор, используемый для отрисовки слоя. Если `null`, будет использован символизатор по умолчанию. |
| keepOpen | Boolean | `true` — оставлять слой открытым после того, как объект [`VectorMapLayer`](../) будет освобождён; иначе `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Создаёт новый экземпляр.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | VectorLayer | Векторный слой. |
| symbolizer | VectorSymbolizer | Символизатор, используемый для отрисовки слоя. Если `null`, будет использован символизатор по умолчанию. |
| labeling | Labeling | Разметка, используемая для подписи объектов в слое. Если `null`, будет использована разметка по умолчанию [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| keepOpen | Boolean | `true` — оставлять слой открытым после того, как объект [`VectorMapLayer`](../) будет освобождён; иначе `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Создаёт новый экземпляр.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | VectorLayer | Векторный слой. |
| symbolizer | VectorSymbolizer | Символизатор, используемый для отрисовки слоя. Если `null`, будет использован символизатор по умолчанию. |
| labeling | Labeling | Разметка, используемая для подписи объектов в слое. Если `null`, будет использована разметка по умолчанию [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Указывает значение для исходной пространственной ссылки (layer\sequence), если оно отсутствует. По умолчанию будет использовано **null**. |
| keepOpen | Boolean | `true` — оставлять слой открытым после того, как объект [`VectorMapLayer`](../) будет освобождён; иначе `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


