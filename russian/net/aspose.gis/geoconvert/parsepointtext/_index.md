---
title: "GeoConvert.ParsePointText"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoConvert. Преобразует строку, содержащую координаты, в объект IPoint."
type: docs
weight: 20
url: /ru/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Преобразует строку, содержащую координаты, в объект IPoint.

```csharp
public static IPoint ParsePointText(string text)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Строка, содержащая координаты для преобразования. Строка должна содержать как широту, так и долготу. Координаты должны быть разделены пробелом, запятой или точкой с запятой. |

### Возвращаемое значение

Объект IPoint с координатами, эквивалентными входной строке.

### Исключения

| исключение | условие |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Примечания

Примеры: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### См. также

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


