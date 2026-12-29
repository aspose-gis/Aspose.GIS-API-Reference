---
title: "Класс WarpOptions"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Raster.WarpOptions. Параметры для растрового искажения"
type: docs
weight: 3870
url: /ru/net/aspose.gis.raster/warpoptions/
---
## WarpOptions class

Опции для растровой деформации.

```csharp
public class WarpOptions
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [WarpOptions](warpoptions/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CellHeight](../../aspose.gis.raster/warpoptions/cellheight/) { get; set; } | Указывает новую высоту растровой ячейки (в целевых геопривязанных единицах). Если значение установлено в 0, [`CellHeight`](./cellheight/) вычисляется автоматически. Значение по умолчанию — "0". |
| [CellWidth](../../aspose.gis.raster/warpoptions/cellwidth/) { get; set; } | Указывает новую ширину растровой ячейки (в целевых геопривязанных единицах). Если значение установлено в 0, [`CellWidth`](./cellwidth/) вычисляется автоматически. Значение по умолчанию — "0". |
| [DefaultSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/defaultspatialreferencesystem/) { get; set; } | Указывает значение для исходной пространственной привязки, если оно отсутствует. |
| [Height](../../aspose.gis.raster/warpoptions/height/) { get; set; } | Указывает высоту выходного растра в пикселях и столбцах. Если значение установлено в 0, высота вычисляется автоматически. Значение по умолчанию — "0". |
| [TargetExtent](../../aspose.gis.raster/warpoptions/targetextent/) { get; set; } | Указывает границы растрового слоя для деформации. Если установить значение `null`, область рассчитывается во время деформации, чтобы включить все ячейки растрового слоя. |
| [TargetSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/targetspatialreferencesystem/) { get; set; } | Указывает целевую пространственную привязку. Если установить значение `null`, используется привязка по умолчанию или исходная привязка. |
| [Width](../../aspose.gis.raster/warpoptions/width/) { get; set; } | Указывает ширину выходного растра в пикселях и столбцах. Если значение установлено в 0, ширина вычисляется автоматически. Значение по умолчанию — "0". |

### См. также

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


