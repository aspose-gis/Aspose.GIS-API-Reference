---
title: "CompoundSpatialReferenceSystem.GetAxis"
second_title: "Справочник API Aspose.GIS для .NET"
description: "CompoundSpatialReferenceSystem метод. Получить ось, описывающую измерение"
type: docs
weight: 130
url: /ru/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/
---
## CompoundSpatialReferenceSystem.GetAxis method

Получить [`Axis`](../../axis/) который описывает измерение.

```csharp
public override Axis GetAxis(int dimension)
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
* class [CompoundSpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../compoundspatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


