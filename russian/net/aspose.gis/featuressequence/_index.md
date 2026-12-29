---
title: "Класс FeaturesSequence"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.FeaturesSequence. FeaturesSequence представляет набор векторных объектов."
type: docs
weight: 1660
url: /ru/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` представляет набор векторных объектов.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Получает коллекцию пользовательских атрибутов для объектов в этом [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Получает систему пространственной привязки этой последовательности объектов. |

## Методы

| Имя | Описание |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Возвращает перечислитель, который проходит по элементам коллекции. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Получает пространственное покрытие этого слоя. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Сохраняет последовательность объектов в слой. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Сохраняет последовательность объектов в слой. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Сохраняет последовательность объектов в слой. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Сохраняет последовательность объектов в слой. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Разделить объекты по типу геометрии. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Выбирает объекты, у которых значение атрибута равно указанному значению. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Выбирает объекты, у которых значение атрибута больше указанного значения. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Выбирает объекты, у которых значение атрибута больше или равно указанному значению. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Фильтрует объекты по экстенту. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Фильтрует объекты на основе объединения всех геометрий в другой последовательности объектов. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Фильтрует объекты на основе указанной геометрии. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Объединение критериев выбора в один запрос с использованием linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Выбирает объекты, у которых значение атрибута не равно указанному значению. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Выбирает объекты, у которых атрибут не равен null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Выбирает объекты, у которых атрибут равен null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Выбирает объекты, у которых атрибут установлен. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Выбирает объекты, у которых значение атрибута меньше указанного значения. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Выбирает объекты, у которых значение атрибута меньше или равно указанному значению. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Выбирает объекты, у которых указанный атрибут не установлен. |

### См. также

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


