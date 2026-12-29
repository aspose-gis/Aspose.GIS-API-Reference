---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Создаёт новый SpatialReferenceSystem на основе строки WKT WellKnown Text."
type: docs
weight: 20
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

Создает новый `SpatialReferenceSystem` на основе строки WKT (Well-Known Text).

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| wkt | String | Строка WKT. |

### Возвращаемое значение

Новый `SpatialReferenceSystem`.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| FormatException | Иерархия значений wkt, их порядок или типы неверны. |
| NotSupportedException | Корневой элемент WKT не поддерживается (например, это FITTED_CS). |

### См. также

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


