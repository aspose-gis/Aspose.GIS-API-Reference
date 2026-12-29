---
title: "Класс FeatureAttributeCollection"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.FeatureAttributeCollection. FeatureAttributeCollection определяет, какие атрибуты доступны для объекта Feature."
type: docs
weight: 1640
url: /ru/net/aspose.gis/featureattributecollection/
---
## FeatureAttributeCollection class

`FeatureAttributeCollection` определяет, какие атрибуты доступны для [`Feature`](../feature/).

```csharp
public sealed class FeatureAttributeCollection : IEnumerable<FeatureAttribute>
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.gis/featureattributecollection/count/) { get; } | Возвращает количество атрибутов в [`Feature`](../feature/). |
| [IsLocked](../../aspose.gis/featureattributecollection/islocked/) { get; } | Возвращает значение, указывающее, заблокирована ли эта коллекция атрибутов. |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; set; } | Получает или задает [`FeatureAttribute`](../featureattribute/) по указанному индексу. |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; } | Получает или задает [`FeatureAttribute`](../featureattribute/) с указанным именем. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.gis/featureattributecollection/add/)(FeatureAttribute) | Добавляет атрибут в коллекцию. |
| [Contains](../../aspose.gis/featureattributecollection/contains/)(string) | Определяет, содержит ли коллекция атрибутов атрибут с указанным именем. |
| [GetEnumerator](../../aspose.gis/featureattributecollection/getenumerator/)() | Возвращает перечислитель, который проходит по элементам коллекции. |
| [IndexOf](../../aspose.gis/featureattributecollection/indexof/)(string) | Ищет атрибут и возвращает его нулевой индекс. |
| [Lock](../../aspose.gis/featureattributecollection/lock/)() | Блокирует эту коллекцию атрибутов, чтобы предотвратить дальнейшие изменения. |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove)(int) | Удаляет атрибут из коллекции. |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove_1)(string) | Удаляет атрибут из коллекции. |

### См. также

* class [FeatureAttribute](../featureattribute/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


