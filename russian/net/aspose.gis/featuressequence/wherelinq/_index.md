---
title: "FeaturesSequence.WhereLinq"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FeaturesSequence. Объединяет критерии выбора в один запрос с использованием linq"
type: docs
weight: 110
url: /ru/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Объединение критериев выбора в один запрос с использованием linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filteringPredicate | Func`2 | Лямбда-функция для фильтрации. |

### Возвращаемое значение

Объекты со значением атрибута, удовлетворяющим условиям выбора.

### Исключения

| исключение | условие |
| --- | --- |
| NullReferenceException | Если базовая последовательность равна null или предикат равен null. |

### См. также

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


