---
title: "SpatialReferenceSystem.GetAxis"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystem. Получить ось, описывающую измерение"
type: docs
weight: 200
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/
---
## SpatialReferenceSystem.GetAxis method

Получить [`Axis`](../../axis/) который описывает измерение.

```csharp
public abstract Axis GetAxis(int dimension)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| измерение | Int32 | Количество измерений. |

### Возвращаемое значение

Axis, описывающая измерение.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* меньше 0 или больше либо равно [`DimensionsCount`](../dimensionscount/) |

### См. также

* class [Axis](../../axis/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


