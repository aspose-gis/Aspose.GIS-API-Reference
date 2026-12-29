---
title: "VectorLayer.ReplaceAt"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Заменяет объект Feature по указанному индексу."
type: docs
weight: 190
url: /ru/net/aspose.gis/vectorlayer/replaceat/
---
## VectorLayer.ReplaceAt method

Заменяет [`Feature`](../../feature/) по указанному индексу.

```csharp
public virtual void ReplaceAt(int index, Feature feature)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | Int32 | Индекс объекта. |
| feature | Feature | Функция для установки. |

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | выбрасывается, если слой не редактируем. |
| ArgumentOutOfRangeException | Индекс выходит за пределы диапазона. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


