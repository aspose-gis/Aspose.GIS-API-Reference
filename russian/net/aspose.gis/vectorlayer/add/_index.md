---
title: "VectorLayer.Add"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Добавляет новый объект в слой, если это поддерживается драйвером VectorLayers."
type: docs
weight: 80
url: /ru/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Добавляет новый объект в слой, если это поддерживается [`VectorLayer`](../)`'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| feature | Feature | Объект для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | выбрасывается, если слой только для чтения. |

### См. также

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Добавляет новый объект с указанным стилем в слой, если это поддерживается [`VectorLayer`](../)`'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| feature | Feature | Объект для добавления. |
| style | IFeatureStyle | Стиль объекта. Используйте `null`, чтобы указать отсутствие стиля. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | выбрасывается, если слой не поддерживает стили или слой только для чтения. |
| InvalidOperationException | выбрасывается, если редактируемый слой не поддерживает стили. |
| ArgumentException | выбрасывается, если стиль не соответствует типу драйвера. |

### См. также

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


