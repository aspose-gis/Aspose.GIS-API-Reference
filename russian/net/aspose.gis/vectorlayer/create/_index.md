---
title: "VectorLayer.Create"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод VectorLayer. Создаёт слой и открывает его для добавления новых объектов."
type: docs
weight: 10
url: /ru/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Создаёт слой и открывает его для добавления новых объектов.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |

### Возвращаемое значение

Слой только для записи.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Создаёт слой и открывает его для добавления новых объектов.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Слой только для записи.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Создаёт слой и открывает его для добавления новых объектов.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |

### Возвращаемое значение

Слой только для записи.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Создаёт слой и открывает его для добавления новых объектов.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Слой только для записи.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка записи объекта в файл. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Создает слой и открывает его для добавления.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), чтобы проверить, поддерживается ли система пространственных ссылок. |

### См. также

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Создает слой и открывает его для добавления.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), чтобы проверить, поддерживается ли система пространственных ссылок. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Создает слой и открывает его для добавления.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), чтобы проверить, поддерживается ли система пространственных ссылок. |

### См. также

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Создает слой и открывает его для добавления.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| драйвер | FileDriver | Драйвер для использования. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| [GisException](../../gisexception/) | Ошибка чтения или записи объекта в/из файла. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Система пространственных ссылок не поддерживается драйвером. Используйте [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/), чтобы проверить, поддерживается ли система пространственных ссылок. |

### См. также

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


