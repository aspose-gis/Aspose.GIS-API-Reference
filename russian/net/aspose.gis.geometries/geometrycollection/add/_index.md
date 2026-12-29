---
title: "GeometryCollection.Add"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeometryCollection. Добавляет указанную геометрию в коллекцию"
type: docs
weight: 110
url: /ru/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Добавляет указанную геометрию в коллекцию.

```csharp
public void Add(IGeometry geometry)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| геометрия | IGeometry | Геометрия для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Коллекция не принимает геометрии этого типа. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) этой геометрии и [`SpatialReferenceSystem`](../spatialreferencesystem/) аргумента оба не `null` и не равны друг другу.` |

### См. также

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


