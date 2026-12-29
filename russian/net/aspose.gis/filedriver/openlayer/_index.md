---
title: "FileDriver.OpenLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileDriver. Открывает слой для чтения"
type: docs
weight: 90
url: /ru/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Открывает слой для чтения.

```csharp
public VectorLayer OpenLayer(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть векторные слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Открывает слой для чтения.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения объекта из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть векторные слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Открывает слой для чтения.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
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
| NotSupportedException | Драйвер не может открыть векторные слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Открывает слой для чтения.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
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
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть векторные слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


