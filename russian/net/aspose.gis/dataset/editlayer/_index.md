---
title: "Dataset.EditLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Dataset. Открывает слой с указанным именем для редактирования"
type: docs
weight: 90
url: /ru/net/aspose.gis/dataset/editlayer/
---
## Dataset.EditLayer method

Открывает слой с указанным именем для редактирования.

```csharp
public abstract VectorLayer EditLayer(string name, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя слоя для редактирования. |
| параметры | DriverOptions | Параметры открытия. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных ссылок для новых геометрий. |

### Возвращаемое значение

Слой открыт для редактирования.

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
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


