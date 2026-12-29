---
title: "FileGdbDriver.CreateDataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileGdbDriver. Создаёт набор данных"
type: docs
weight: 50
url: /ru/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Создает набор данных.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открывать наборы данных (см. [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Создает набор данных.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открывать наборы данных (см. [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Создает набор данных.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открывать наборы данных (см. [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


