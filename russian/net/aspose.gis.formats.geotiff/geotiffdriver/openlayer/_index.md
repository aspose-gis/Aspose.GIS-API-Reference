---
title: "GeoTiffDriver.OpenLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "GeoTiffDriver метод. Открывает слой для чтения"
type: docs
weight: 20
url: /ru/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Открывает слой для чтения.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | RasterDriverOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Объект Options имеет неправильный тип для этого драйвера. |
| ArgumentNullException | Путь равен `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть растровые слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | GeoTiffOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | GeoTiffOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


