---
title: "Geometry.FromBinary"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Создаёт геометрию из её представления WellKnown Binary"
type: docs
weight: 470
url: /ru/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Создает геометрию из её представления Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| wkb | Byte[] | Представление Well-Known Binary геометрии. |

### Возвращаемое значение

Геометрия, представляемая аргументом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен null. |
| NotSupportedException | Аргумент представляет геометрию неподдерживаемого типа. |
| FormatException | Аргумент не является корректным Well-Known Binary. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Создает геометрию из её представления Well-Known Binary.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| wkb | Byte[] | Представление Well-Known Binary геометрии. |
| spatialReferenceSystem | SpatialReferenceSystem | Система пространственных ссылок, которая будет назначена геометрии. |

### Возвращаемое значение

Геометрия, представляемая аргументом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен null. |
| NotSupportedException | Аргумент представляет геометрию неподдерживаемого типа. |
| FormatException | Аргумент не является корректным Well-Known Binary. |

## Примечания

Если после геометрии есть лишние байты, генерируется исключение FormatException.

### См. также

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


