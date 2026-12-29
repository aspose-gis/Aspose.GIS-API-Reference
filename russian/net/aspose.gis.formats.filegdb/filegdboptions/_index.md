---
title: "Класс FileGdbOptions"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Formats.FileGdb.FileGdbOptions. Параметры драйвера, специфичные для формата FileGDB"
type: docs
weight: 1860
url: /ru/net/aspose.gis.formats.filegdb/filegdboptions/
---
## FileGdbOptions class

Опции драйвера, специфичные для формата FileGDB.

```csharp
public sealed class FileGdbOptions : DriverOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FileGdbOptions](filegdboptions/)() | Создать новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Определяет, закрывать ли незакрытый LinearRing в каждой геометрии. По умолчанию `false`. |
| [CoordinatePrecisionGrid](../../aspose.gis.formats.filegdb/filegdboptions/coordinateprecisiongrid/) { get; set; } | Сетка точности координат, используемая в новом слое. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Определяет, добавлять ли новую точку посередине каждого сегмента геометрии. По умолчанию `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Определяет, удалять ли близкие точки в каждой геометрии. По умолчанию `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Определяет расстояние для [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). По умолчанию `0`. |
| [EnsureValidCoordinatesRange](../../aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/) { get; set; } | Определяет, должны ли координаты находиться в допустимом диапазоне. |
| [ExpectedGeometryType](../../aspose.gis.formats.filegdb/filegdboptions/expectedgeometrytype/) { get; set; } | Ожидаемый тип геометрии для слоя. Если эта опция установлена, допускается добавление только геометрий этого типа |
| [GeometryFieldName](../../aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/) { get; set; } | Имя поля геометрии. |
| [HasM](../../aspose.gis.formats.filegdb/filegdboptions/hasm/) { get; set; } | Могут ли геометрии слоя иметь координату 'm'. По умолчанию true |
| [HasZ](../../aspose.gis.formats.filegdb/filegdboptions/hasz/) { get; set; } | Могут ли геометрии слоя иметь координату 'z'. По умолчанию true |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Допуск, используемый для линеаризации криволинейных геометрий. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате M, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [MTolerance](../../aspose.gis.formats.filegdb/filegdboptions/mtolerance/) { get; set; } | Допуск привязки по M. |
| [ObjectIdFieldName](../../aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/) { get; set; } | Имя поля идентификатора объекта. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Определяет, удалять ли точки, лежащие на одном сегменте в каждой геометрии. По умолчанию `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Определяет расстояние для [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). По умолчанию `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Определяет, следует ли проверять геометрии при их добавлении в слой. Если установлено `true`, для каждой геометрии при добавлении в слой вызывается [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/), и если проверка не проходит ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) возвращает `false`), выбрасывается [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Определяет, разрешено ли преобразование полигонов или мультиполигонов в линию. По умолчанию `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координатам X и Y, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [XYTolerance](../../aspose.gis.formats.filegdb/filegdboptions/xytolerance/) { get; set; } | Допуск привязки по X и Y. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате Z, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZTolerance](../../aspose.gis.formats.filegdb/filegdboptions/ztolerance/) { get; set; } | Допуск привязки по Z. |

### См. также

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


