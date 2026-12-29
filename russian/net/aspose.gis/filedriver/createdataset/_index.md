---
title: "FileDriver.CreateDataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileDriver. Создаёт набор данных"
type: docs
weight: 50
url: /ru/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Создает набор данных.

```csharp
public Dataset CreateDataset(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к набору данных. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка создания набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Создает набор данных.

```csharp
public Dataset CreateDataset(AbstractPath path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к набору данных. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка создания набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Создает набор данных.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к набору данных. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка создания набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Создает набор данных.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к набору данных. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка создания набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Набор данных уже существует. |

### См. также

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


