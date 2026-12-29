---
title: "Класс RasterLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Raster.RasterLayer класс. Представляет растровый слой"
type: docs
weight: 3830
url: /ru/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Представляет растровый слой.

```csharp
public abstract class RasterLayer : IDisposable
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Получает количество каналов в растровом слое. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Получает границы растра. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Получает размер ячейки или пикселя растра. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Получает [`Driver`](./driver/), который создал этот слой. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Получает высоту растра в пикселях. Также известна как количество строк. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Получает значения, представляющие фон или «нет данных» растра. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Получает систему пространственной привязки растра. Может быть `null`, если неизвестна. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Получает координату x верхнего левого угла растра. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Получает координату y верхнего левого угла растра. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Получает ширину растра в пикселях. Также известна как количество столбцов. |

## Методы

| Имя | Описание |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Обрезает растровый слой, используя маску канала). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Обрезает растровый слой, используя форму (и маску канала). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Освобождает ресурсы, используемые `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Получает канал по указанному индексу. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Вычисляет пространственную область этого слоя. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Преобразует указанную колонку и строку в пространственную координату. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Вычисляет сводную статистику, включающую количество, сумму, среднее, минимум, максимум. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Читает значения в указанной ячейке. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Читает значения в указанном блоке как одномерный массив. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Читает и обрабатывает значения каналов в выражении. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Преобразует растровый слой в другой. |

### См. также

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


