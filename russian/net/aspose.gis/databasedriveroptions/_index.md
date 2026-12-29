---
title: "Класс DatabaseDriverOptions"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.DatabaseDriverOptions. Параметры для DatabaseDriver"
type: docs
weight: 1420
url: /ru/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Параметры для [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Свойства

| Имя | Описание |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Определяет, закрывать ли незакрытый LinearRing в каждой геометрии. По умолчанию `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Определяет, добавлять ли новую точку посередине каждого сегмента геометрии. По умолчанию `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Определяет, удалять ли близкие точки в каждой геометрии. По умолчанию `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Определяет расстояние для [`DeleteNearPoints`](../driveroptions/deletenearpoints/). По умолчанию `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Допуск, используемый для линеаризации криволинейных геометрий. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/), который будет применяться к координате M, когда геометрии добавляются в [`VectorLayer`](../vectorlayer/) или читаются из [`VectorLayer`](../vectorlayer/). Значение по умолчанию — [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Определяет, удалять ли точки, лежащие на одном сегменте в каждой геометрии. По умолчанию `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Определяет расстояние для [`SimplifySegments`](../driveroptions/simplifysegments/). По умолчанию `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Определяет, как следует обрабатывать SRS неизвестных геометрий для базы данных при их добавлении в слой. Значение по умолчанию — ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Определяет, следует ли проверять геометрии при их добавлении в слой. Если установлено `true`, для каждой геометрии при добавлении в слой вызывается [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/), и если проверка не проходит ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) возвращает `false`), выбрасывается [`GisException`](../gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Определяет, разрешено ли преобразование полигонов или мультиполигонов в линию. По умолчанию `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/), который будет применяться к координатам X и Y, когда геометрии добавляются в [`VectorLayer`](../vectorlayer/) или читаются из [`VectorLayer`](../vectorlayer/). Значение по умолчанию — [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/), который будет применяться к координате Z, когда геометрии добавляются в [`VectorLayer`](../vectorlayer/) или читаются из [`VectorLayer`](../vectorlayer/). Значение по умолчанию — [`Exact`](../precisionmodel/exact/). |

### См. также

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


