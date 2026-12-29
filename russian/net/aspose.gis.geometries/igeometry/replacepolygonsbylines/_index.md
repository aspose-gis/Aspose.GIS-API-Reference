---
title: "IGeometry.ReplacePolygonsByLines"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Получает полигоны, представленные как линии этой геометрии"
type: docs
weight: 300
url: /ru/net/aspose.gis.geometries/igeometry/replacepolygonsbylines/
---
## IGeometry.ReplacePolygonsByLines method

Получает полигоны, представленные в виде линий этой геометрии.

```csharp
public IGeometry ReplacePolygonsByLines()
```

### Возвращаемое значение

Геометрия, не содержащая полигональных геометрий. Применяются следующие преобразования: Полигоны линеаризуются (преобразуются в LineString) MultiPolygon объединяются в MultiLineString

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException |  |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


