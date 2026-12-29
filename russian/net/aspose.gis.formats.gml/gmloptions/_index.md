---
title: "Класс GmlOptions"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Formats.Gml.GmlOptions. Специфические для драйвера параметры формата GML."
type: docs
weight: 1960
url: /ru/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

Параметры драйвера для формата GML.

```csharp
public class GmlOptions : DriverOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GmlOptions](gmloptions/)() | Создать новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Определяет, закрывать ли незакрытый LinearRing в каждой геометрии. По умолчанию `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Определяет, добавлять ли новую точку посередине каждого сегмента геометрии. По умолчанию `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Определяет, удалять ли близкие точки в каждой геометрии. По умолчанию `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Определяет расстояние для [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). По умолчанию `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Допуск, используемый для линеаризации криволинейных геометрий. |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Определяет, разрешено ли Aspose.GIS загружать XML‑схемы из Интернета. Если установлено `false`, схемы с абсолютными URI, которые не начинаются с 'file://', не будут загружаться. По умолчанию `false`. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате M, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | Получает или задает строку, используемую для разделения компонентов вложенных атрибутов. По умолчанию "_". |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | Определяет, разрешено ли Aspose.GIS разбирать атрибуты в файле Gml, когда XML‑схема отсутствует или не может быть загружена. Если установлено `true`, чтение Aspose.GIS не требует наличия XML‑схемы. По умолчанию `false`. |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | Список пар URI, разделённых пробелами. Первый URI в каждой паре — URI пространства имён, второй URI — путь к XML‑схеме этого пространства имён. Если установлено `null`, [`GmlDriver`](../gmldriver/) попытается прочитать schemaLocation из корневого элемента документа. По умолчанию `null`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Определяет, удалять ли точки, лежащие на одном сегменте в каждой геометрии. По умолчанию `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Определяет расстояние для [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). По умолчанию `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Определяет, следует ли проверять геометрии при их добавлении в слой. Если установлено `true`, для каждой геометрии при добавлении в слой вызывается [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/), и если проверка не проходит ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) возвращает `false`), выбрасывается [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Определяет, разрешено ли преобразование полигонов или мультиполигонов в линию. По умолчанию `false`. |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | [`XmlResolver`](./xmlresolver/) используется для разрешения внешних ресурсов. По умолчанию XmlUrlResolver. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координатам X и Y, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Модель точности [`PrecisionModel`](../../aspose.gis/precisionmodel/), которая будет применяться к координате Z, когда геометрии добавляются в [`VectorLayer`](../../aspose.gis/vectorlayer/) или читаются из [`VectorLayer`](../../aspose.gis/vectorlayer/). Значение по умолчанию — [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### См. также

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)


