---
title: "SpatialReferenceSystem.TryCreateFromEpsg"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создаёт систему пространственных ссылок на основе указанного кода EPSG"
type: docs
weight: 400
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/
---
## SpatialReferenceSystem.TryCreateFromEpsg method

Создать пространственную систему координат на основе указанного кода EPSG.

```csharp
public static bool TryCreateFromEpsg(int epsg, out SpatialReferenceSystem value)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| epsg | Int32 | Код EPSG системы пространственных ссылок. |
| значение | SpatialReferenceSystem& | Когда этот метод возвращает `true`, содержит SRS с указанным кодом EPSG; в противном случае содержит `null`. |

### Возвращаемое значение

`true`, если указанный код EPSG известен и SRS был создан; `false` в противном случае.

### См. также

* method [CreateFromEpsg](../createfromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


