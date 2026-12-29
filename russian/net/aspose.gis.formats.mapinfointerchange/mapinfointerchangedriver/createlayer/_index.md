---
title: "MapInfoInterchangeDriver.CreateLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод MapInfoInterchangeDriver. Создает слой и открывает его для добавления новых объектов"
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.mapinfointerchange/mapinfointerchangedriver/createlayer/
---
## CreateLayer(string, MapInfoInterchangeOptions) {#createlayer_7}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | MapInfoInterchangeOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Слой уже существует. |

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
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
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, MapInfoInterchangeOptions, SpatialReferenceSystem) {#createlayer_8}

Создает слой и открывает его для добавления новых объектов.

```csharp
public VectorLayer CreateLayer(string path, MapInfoInterchangeOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | MapInfoInterchangeOptions | Параметры, специфичные для драйвера. |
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
* class [MapInfoInterchangeOptions](../../mapinfointerchangeoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [MapInfoInterchangeDriver](../)
* namespace [Aspose.Gis.Formats.MapInfoInterchange](../../mapinfointerchangedriver/)
* assembly [Aspose.GIS](../../../)


