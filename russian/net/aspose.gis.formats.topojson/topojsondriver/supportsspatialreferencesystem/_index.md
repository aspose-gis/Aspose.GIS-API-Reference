---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод TopoJsonDriver. Определяет, поддерживается ли указанная система пространственных ссылок драйвером"
type: docs
weight: 60
url: /ru/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Определяет, поддерживается ли указанная система координат драйвером.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Булево значение, указывающее, поддерживается ли указанная система пространственных координат драйвером.

## Примечания

Для TopoJSON единственной поддерживаемой системой пространственных ссылок является 'null', поскольку нет способа хранить информацию о системе пространственных ссылок в файле TopoJSON, и спецификация TopoJSON не указывает, какая система пространственных ссылок используется для геометрий в файле TopoJSON.

### См. также

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


