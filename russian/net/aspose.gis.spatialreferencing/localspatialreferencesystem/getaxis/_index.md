---
title: "LocalSpatialReferenceSystem.GetAxis"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод LocalSpatialReferenceSystem. Получить ось, описывающую измерение"
type: docs
weight: 100
url: /ru/net/aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/
---
## LocalSpatialReferenceSystem.GetAxis method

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
* class [LocalSpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../localspatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


