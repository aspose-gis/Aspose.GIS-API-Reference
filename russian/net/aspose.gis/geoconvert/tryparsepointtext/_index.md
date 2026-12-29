---
title: "GeoConvert.TryParsePointText"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoConvert. Преобразует строку, содержащую координаты, в объект IPoint. Возвращаемое значение указывает, удалось ли преобразование."
type: docs
weight: 30
url: /ru/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Преобразует строку, содержащую координаты, в объект IPoint. Возвращаемое значение указывает, удалось ли преобразование.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Строка, содержащая координаты для преобразования. Строка должна содержать как широту, так и долготу. Координаты должны быть разделены пробелом, запятой или точкой с запятой. |
| точка | IPoint& | При возврате этого метода содержит объект IPoint с разобранными координатами, если преобразование удалось, или null, если преобразование не удалось. |

### Возвращаемое значение

True, если текст был успешно разобран, иначе False.

## Примечания

Примеры: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### См. также

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


