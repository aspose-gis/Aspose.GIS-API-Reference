---
title: "FeatureAttributeCollection.Item"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FeatureAttributeCollection. Получает или задает объект FeatureAttribute по указанному индексу"
type: docs
weight: 30
url: /ru/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Получает или задает [`FeatureAttribute`](../../featureattribute/) по указанному индексу.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Параметр | Описание |
| --- | --- |
| индекс | Нулевой индекс атрибута для получения или установки. |

### Возвращаемое значение

Атрибут по указанному индексу.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Индекс выходит за пределы диапазона. |
| InvalidOperationException | Попытка изменить заблокированную коллекцию. |

### См. также

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Получает или задает [`FeatureAttribute`](../../featureattribute/) с указанным именем.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Параметр | Описание |
| --- | --- |
| имя | Имя атрибутов. |

### Возвращаемое значение

Атрибут с указанным именем или `null`, если он не найден.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Имя атрибута равно `null`. |

### См. также

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


