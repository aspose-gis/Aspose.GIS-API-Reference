---
title: "Класс FileGdbCoordinatePrecisionGrid"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid класс. Сетка точности координат внутри слоя FileGDB"
type: docs
weight: 1840
url: /ru/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Сетка точности координат внутри слоя FileGDB.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Получает или задает начало координаты M. Если установлено `null`, используется значение по умолчанию. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Получает или задает масштаб координаты M. Если установлено `null`, используется значение по умолчанию. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Получает или задает начало координаты X. Если установить `null`, используется значение по умолчанию. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Получает или задает масштаб координат X и Y. Если установить `null`, используется значение по умолчанию. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Получает или задает начало координаты Y. Если установить `null`, используется значение по умолчанию. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Получает или задает начало координаты Z. Если установить `null`, используется значение по умолчанию. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Получает или задает масштаб координаты Z. Если установить `null`, используется значение по умолчанию. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Создает новый `FileGdbCoordinatePrecisionGrid`, так чтобы все значения внутри прямоугольника были представимы. |

## Примечания

Сетка точности координат определяет допустимую область и разрешение координат в слое FileGDB. Начало определяет путь к сетке точности координат в пространстве. Масштаб определяет разрешение (чем больше масштаб, тем более точные значения записываются). Сетка точности указывает допустимый диапазон значений координат:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Каждая координата в [`VectorLayer`](../../aspose.gis/vectorlayer/) должна находиться в этом диапазоне. Координаты, выходящие за пределы диапазона, могут вызвать ошибки чтения позже и будут обработаны неверно в ArcGIS. Если вы не указываете какие‑либо свойства (оставляете их `null`), будут использованы значения по умолчанию. Значения по умолчанию зависят от [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) у [`VectorLayer`](../../aspose.gis/vectorlayer/). Для географических [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) значения по умолчанию:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Для проецируемых [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) значения по умолчанию:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

где `XYTolerance`, `ZTolerance` и `MTolerance` — значения из [`FileGdbOptions`](../filegdboptions/).

### См. также

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


