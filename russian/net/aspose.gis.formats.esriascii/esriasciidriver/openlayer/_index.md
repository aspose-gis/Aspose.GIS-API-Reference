---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод EsriAsciiDriver. Открывает слой для чтения"
type: docs
weight: 20
url: /ru/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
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
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | String | Путь к файлу. |
| параметры | EsriAsciiOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Открывает слой для чтения.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| путь | AbstractPath | Путь к файлу. |
| параметры | EsriAsciiOptions | Параметры, специфичные для драйвера. |

### Возвращаемое значение

Экземпляр [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


