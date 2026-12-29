---
title: "MapInfoTabDriver.CreateLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод MapInfoTabDriver. Создаёт слой и открывает его для добавления новых объектов."
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.mapinfotab/mapinfotabdriver/createlayer/
---
## CreateLayer(string, MapInfoTabOptions) {#createlayer_9}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(string path, MapInfoTabOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | MapInfoTabOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoTabOptions](../../mapinfotaboptions/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, MapInfoTabOptions) {#createlayer_3}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(AbstractPath path, MapInfoTabOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | MapInfoTabOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [MapInfoTabOptions](../../mapinfotaboptions/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Создает слой и открывает его для добавления новых объектов.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | DriverOptions | Параметры, специфичные для драйвера. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, MapInfoTabOptions, SpatialReferenceSystem) {#createlayer_4}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(AbstractPath path, MapInfoTabOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | MapInfoTabOptions | Параметры, специфичные для драйвера. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |
| NotSupportedException | Система пространственных координат не поддерживается драйвером. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [MapInfoTabOptions](../../mapinfotaboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoTabDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../mapinfotabdriver/)
* assembly [Aspose.GIS](../../../)


