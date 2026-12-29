---
title: "RasterLayer.GetSpatialPoint"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RasterLayer. Преобразует указанные столбец и строку в пространственную координату"
type: docs
weight: 150
url: /ru/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Преобразует указанную колонку и строку в пространственную координату.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| cellX | Int32 | Значение столбца (x‑координата). Нумерация начинается с 0. |
| cellY | Int32 | Значение строки (y‑координата). Нумерация начинается с 0. |

### Возвращаемое значение

Возвращает x‑координату верхнего левого угла, заданную столбцом и строкой.

## Примечания

Если любой из параметров передан за пределы соответствующего измерения растра, будут возвращены координаты за пределами растра, при условии, что сетка растра применима за его границами.

### См. также

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


