---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод FileDriver. Определяет, поддерживается ли указанная система координат драйвером"
type: docs
weight: 100
url: /ru/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Определяет, поддерживается ли указанная система координат драйвером.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных координат. |

### Возвращаемое значение

Булево значение, указывающее, поддерживается ли указанная система координат драйвером. `null` считается поддерживаемым любым драйвером.

## Примечания

Если система координат не поддерживается, и вы передаете её в метод [`CreateLayer`](../createlayer/), будет выброшено исключение NotSupportedException.

### См. также

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


