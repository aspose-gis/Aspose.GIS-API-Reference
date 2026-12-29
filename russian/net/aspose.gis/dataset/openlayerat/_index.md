---
title: "Dataset.OpenLayerAt"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Dataset. Открывает слой по указанному индексу для чтения"
type: docs
weight: 140
url: /ru/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Открывает слой по указанному индексу для чтения.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | Int32 | Индекс слоя для открытия. |
| параметры | DriverOptions | Параметры открытия. |

### Возвращаемое значение

Слой открыт для чтения.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неверный тип для этого набора данных. |
| ArgumentOutOfRangeException | Индекс выходит за пределы диапазона |
| ArgumentException | Объект Options имеет неверный тип для этого набора данных. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из слоя. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


