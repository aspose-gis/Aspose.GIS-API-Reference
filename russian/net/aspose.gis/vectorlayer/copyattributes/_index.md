---
title: "VectorLayer.CopyAttributes"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Копирует атрибуты другого VectorLayer в текущий"
type: docs
weight: 110
url: /ru/net/aspose.gis/vectorlayer/copyattributes/
---
## CopyAttributes(FeaturesSequence) {#copyattributes}

Копирует атрибуты другого [`VectorLayer`](../) в текущий.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов, из которой копировать атрибуты. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Входной слой равен `null`. |

### См. также

* class [FeaturesSequence](../../featuressequence/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## CopyAttributes(FeaturesSequence, IAttributesConverter) {#copyattributes_1}

Копирует атрибуты другого [`VectorLayer`](../) в текущий.

```csharp
public void CopyAttributes(FeaturesSequence featuresSequence, IAttributesConverter converter)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Последовательность объектов, из которой копировать атрибуты. |
| converter | IAttributesConverter | Экземпляр пользовательского [`IAttributesConverter`](../../iattributesconverter/), который будет обрабатывать атрибуты по одному. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Входной слой равен `null`. |

### См. также

* class [FeaturesSequence](../../featuressequence/)
* interface [IAttributesConverter](../../iattributesconverter/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


