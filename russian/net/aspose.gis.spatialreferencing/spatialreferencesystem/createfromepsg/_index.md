---
title: "SpatialReferenceSystem.CreateFromEpsg"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создаёт систему пространственных ссылок на основе указанного кода EPSG"
type: docs
weight: 10
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/
---
## SpatialReferenceSystem.CreateFromEpsg method

Создать пространственную систему координат на основе указанного кода EPSG.

```csharp
public static SpatialReferenceSystem CreateFromEpsg(int epsg)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| epsg | Int32 | Код EPSG системы пространственных ссылок. |

### Возвращаемое значение

Новая система пространственных ссылок с указанным кодом EPSG.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Аргумент не является положительным. |
| NotSupportedException | Указанный код EPSG неизвестен. |

### См. также

* method [TryCreateFromEpsg](../trycreatefromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


