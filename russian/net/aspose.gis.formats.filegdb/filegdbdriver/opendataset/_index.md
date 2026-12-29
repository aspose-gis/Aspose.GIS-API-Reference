---
title: "FileGdbDriver.OpenDataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileGdbDriver. Открывает набор данных"
type: docs
weight: 80
url: /ru/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Открывает набор данных.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к набору данных. |
| параметры | FileGdbOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../../aspose.gis/dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения слоя из набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Открывает набор данных.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к набору данных. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../../aspose.gis/dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения слоя из набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Открывает набор данных.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к набору данных. |
| параметры | FileGdbOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../../aspose.gis/dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения слоя из набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


