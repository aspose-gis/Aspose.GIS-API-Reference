---
title: "Класс TopoJsonOptions"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Formats.TopoJson.TopoJsonOptions. Параметры, специфичные для драйвера, для формата TopoJSON"
type: docs
weight: 2370
url: /ru/net/aspose.gis.formats.topojson/topojsonoptions/
---
## TopoJsonOptions class

Опции драйвера, специфичные для формата TopoJSON.

```csharp
public class TopoJsonOptions : DriverOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TopoJsonOptions](topojsonoptions/)() | Создать новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Определяет, закрывать ли незакрытый LinearRing в каждой геометрии. По умолчанию `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Определяет, добавлять ли новую точку посередине каждого сегмента геометрии. По умолчанию `false`. |
| [DefaultObjectName](../../aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/) { get; set; } | Имя объекта, в который по умолчанию помещаются объекты (features). |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Определяет, удалять ли близкие точки в каждой геометрии. По умолчанию `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Определяет расстояние для [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). По умолчанию `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Допуск, используемый для линеаризации криволинейных геометрий. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате M, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.topojson/topojsonoptions/nestedpropertiesseparator/) { get; set; } | Получает или задает строку, используемую для разделения компонентов вложенных атрибутов. По умолчанию "_". |
| [ObjectNameAttribute](../../aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/) { get; set; } | Имя атрибута, отражающего имя объекта, содержащего объект (feature). |
| [QuantizationNumber](../../aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/) { get; set; } | Указывает число квантизации, используемое для квантизации координат и дельта‑кодирования дуг в выходном TopoJSON. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Определяет, удалять ли точки, лежащие на одном сегменте в каждой геометрии. По умолчанию `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Определяет расстояние для [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). По умолчанию `0`. |
| [Transform](../../aspose.gis.formats.topojson/topojsonoptions/transform/) { get; set; } | Указывает объект трансформации, используемый для квантизации координат и дельта‑кодирования дуг в выходном TopoJSON. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Определяет, следует ли проверять геометрии при их добавлении в слой. Если установлено `true`, для каждой геометрии при добавлении в слой вызывается [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/), и если проверка не проходит ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) возвращает `false`), выбрасывается [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Определяет, разрешено ли преобразование полигонов или мультиполигонов в линию. По умолчанию `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координатам X и Y, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате Z, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### См. также

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.TopoJson](../../aspose.gis.formats.topojson/)
* assembly [Aspose.GIS](../../)


