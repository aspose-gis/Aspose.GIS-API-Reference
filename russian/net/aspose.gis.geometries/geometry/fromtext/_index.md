---
title: "Geometry.FromText"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Создаёт геометрию из её представления WellKnown Text"
type: docs
weight: 480
url: /ru/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Создает геометрию из её представления Well-Known Text.

```csharp
public static IGeometry FromText(string wkt)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| wkt | String | Представление Well-Known Text геометрии. |

### Возвращаемое значение

Геометрия, представляемая аргументом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен null. |
| NotSupportedException | Аргумент представляет геометрию неподдерживаемого типа. |
| FormatException | Аргумент не является корректным Well-Known Text. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Создает геометрию из её представления Well-Known Text.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| wkt | String | Представление Well-Known Text геометрии. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных ссылок, которая будет назначена геометрии. |

### Возвращаемое значение

Геометрия, представляемая аргументом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен null. |
| NotSupportedException | Аргумент представляет геометрию неподдерживаемого типа. |
| FormatException | Аргумент не является корректным Well-Known Text. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


