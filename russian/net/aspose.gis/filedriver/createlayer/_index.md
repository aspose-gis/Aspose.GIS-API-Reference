---
title: "FileDriver.CreateLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileDriver. Создаёт слой и открывает его для добавления"
type: docs
weight: 60
url: /ru/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(string path)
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
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может создать векторные слои (см. [`CanCreateLayers`](../cancreatelayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может создать векторные слои (см. [`CanCreateLayers`](../cancreatelayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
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
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может создать векторные слои (см. [`CanCreateLayers`](../cancreatelayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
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
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может создать векторные слои (см. [`CanCreateLayers`](../cancreatelayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) для проверки, поддерживается ли система пространственных ссылок. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) для проверки, поддерживается ли система пространственных ссылок. |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Создает слой и открывает его для добавления.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) для проверки, поддерживается ли система пространственных ссылок. |
| NotSupportedException | Драйвер не может создать векторные слои (см. [`CanCreateLayers`](../cancreatelayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Создает слой и открывает его для добавления.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) для проверки, поддерживается ли система пространственных ссылок. |
| NotSupportedException | Драйвер не может создать векторные слои (см. [`CanCreateLayers`](../cancreatelayers/)). |

### См. также

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


