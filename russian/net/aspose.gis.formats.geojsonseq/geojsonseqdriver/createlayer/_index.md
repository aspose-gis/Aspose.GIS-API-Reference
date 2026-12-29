---
title: "GeoJsonSeqDriver.CreateLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoJsonSeqDriver. Создает слой и открывает его для добавления новых объектов"
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/
---
## CreateLayer(string, GeoJsonSeqOptions) {#createlayer_9}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(string path, GeoJsonSeqOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | GeoJsonSeqOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [GeoJsonSeqOptions](../../geojsonseqoptions/)
* class [GeoJsonSeqDriver](../)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../geojsonseqdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GeoJsonSeqOptions) {#createlayer_3}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GeoJsonSeqOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | GeoJsonSeqOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoJsonSeqOptions](../../geojsonseqoptions/)
* class [GeoJsonSeqDriver](../)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../geojsonseqdriver/)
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
* class [GeoJsonSeqDriver](../)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../geojsonseqdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, GeoJsonSeqOptions, SpatialReferenceSystem) {#createlayer_4}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(AbstractPath path, GeoJsonSeqOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | GeoJsonSeqOptions | Параметры, специфичные для драйвера. |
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
* class [GeoJsonSeqOptions](../../geojsonseqoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GeoJsonSeqDriver](../)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../geojsonseqdriver/)
* assembly [Aspose.GIS](../../../)


