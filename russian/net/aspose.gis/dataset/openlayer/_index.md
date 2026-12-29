---
title: "Dataset.OpenLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Dataset. Открывает слой с указанным именем для чтения"
type: docs
weight: 130
url: /ru/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Открывает слой с указанным именем для чтения.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя слоя для открытия. |
| параметры | DriverOptions | Параметры открытия. |

### Возвращаемое значение

Слой открыт для чтения.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Слой с указанным именем не существует; объект Options имеет неверный тип для этого набора данных. |
| ArgumentException | Объект Options имеет неверный тип для этого набора данных. |
| ArgumentNullException | Имя равно `null`. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из слоя. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


