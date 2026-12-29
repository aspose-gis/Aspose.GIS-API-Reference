---
title: "FileDriver.EditLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileDriver. Открывает слой для редактирования"
type: docs
weight: 70
url: /ru/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Открывает слой для редактирования.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из файла. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Открывает слой для редактирования.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из файла. |
| NotSupportedException | Драйвер не может редактировать слои. |
| IOException | Произошла ошибка ввода/вывода. |

## Примечания

Драйвер создаёт внутренний слой со всеми объектами. Но у нас есть возможность использовать дисковое пространство вместо ОЗУ. Существуют драйверы для более оптимального использования ресурсов (см. документацию конкретного драйвера). Также драйвер может редактировать слой, если он может создавать и открывать слои.

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


