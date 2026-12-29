---
title: "SpatialReferenceSystem.GetUnit"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Получить единицу измерения."
type: docs
weight: 210
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/getunit/
---
## SpatialReferenceSystem.GetUnit method

Получить [`Unit`](../../unit/) измерения.

```csharp
public abstract Unit GetUnit(int dimension)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| измерение | Int32 | Количество измерений. |

### Возвращаемое значение

Unit измерения.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* меньше 0 или больше либо равно [`DimensionsCount`](../dimensionscount/) |

### См. также

* class [Unit](../../unit/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


