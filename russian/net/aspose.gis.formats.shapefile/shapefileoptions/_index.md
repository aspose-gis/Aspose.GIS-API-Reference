---
title: "Класс ShapefileOptions"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Formats.Shapefile.ShapefileOptions. Параметры, специфичные для драйвера, формата Shapefile. В данный момент драйвер не предоставляет настраиваемых параметров"
type: docs
weight: 2320
url: /ru/net/aspose.gis.formats.shapefile/shapefileoptions/
---
## ShapefileOptions class

Параметры драйвера для формата Shapefile. В данный момент драйвер не предоставляет настраиваемых параметров.

```csharp
public class ShapefileOptions : DriverOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ShapefileOptions](shapefileoptions/)() | Создать новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Определяет, закрывать ли незакрытый LinearRing в каждой геометрии. По умолчанию `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Определяет, добавлять ли новую точку посередине каждого сегмента геометрии. По умолчанию `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Определяет, удалять ли близкие точки в каждой геометрии. По умолчанию `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Определяет расстояние для [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). По умолчанию `0`. |
| [IsIgnoreWrongData](../../aspose.gis.formats.shapefile/shapefileoptions/isignorewrongdata/) { get; set; } | Определяет, следует ли бросать исключение при разборе неверных данных или устанавливать для них значения по умолчанию |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Допуск, используемый для линеаризации криволинейных геометрий. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате M, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Определяет, удалять ли точки, лежащие на одном сегменте в каждой геометрии. По умолчанию `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Определяет расстояние для [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). По умолчанию `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Определяет, следует ли проверять геометрии при их добавлении в слой. Если установлено `true`, для каждой геометрии при добавлении в слой вызывается [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/), и если проверка не проходит ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) возвращает `false`), выбрасывается [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Определяет, разрешено ли преобразование полигонов или мультиполигонов в линию. По умолчанию `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координатам X и Y, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате Z, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### См. также

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Shapefile](../../aspose.gis.formats.shapefile/)
* assembly [Aspose.GIS](../../)


