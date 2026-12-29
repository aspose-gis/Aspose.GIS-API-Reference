---
title: "VectorLayer.Item"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство VectorLayer. Возвращает объект Feature по указанному индексу."
type: docs
weight: 70
url: /ru/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Возвращает [`Feature`](../../feature/) по указанному индексу.

```csharp
public virtual Feature this[int index] { get; }
```

| Параметр | Описание |
| --- | --- |
| индекс | Индекс объекта. |

### Property Value

Объект [`Feature`](../../feature/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | выбрасывается, если слой открыт только для записи. |
| ArgumentOutOfRangeException | Индекс выходит за пределы диапазона. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из файла. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


