---
title: "RasterDriver.OpenLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RasterDriver. Открывает слой для чтения"
type: docs
weight: 20
url: /ru/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Открывает слой для чтения.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(string path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть растровые слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Путь равен `null`. |
| IOException | Произошла ошибка ввода/вывода. |
| NotSupportedException | Драйвер не может открыть растровые слои (см. [`CanOpenLayers`](../canopenlayers/)). |

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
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
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


