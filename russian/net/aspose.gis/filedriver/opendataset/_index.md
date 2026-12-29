---
title: "FileDriver.OpenDataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileDriver. Открывает набор данных"
type: docs
weight: 80
url: /ru/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Открывает набор данных.

```csharp
public Dataset OpenDataset(string path)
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
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Открывает набор данных.

```csharp
public Dataset OpenDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Открывает набор данных.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Открывает набор данных.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть наборы данных (см. [`CanOpenDatasets`](../canopendatasets/)). |

### См. также

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


