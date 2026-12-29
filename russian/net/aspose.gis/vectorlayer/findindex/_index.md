---
title: "VectorLayer.FindIndex"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Поиск индекса объекта согласно условию"
type: docs
weight: 140
url: /ru/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Поиск индекса [`Feature`](../../feature/) согласно условию.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| match | Func`2 | Предикат для поиска. |

### Возвращаемое значение

Индекс, начинающийся с нуля, первого вхождения [`Feature`](../../feature/), соответствующего условиям, определённым *match*, если найдено; в противном случае -1.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Если предикат равен null. |

### См. также

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


