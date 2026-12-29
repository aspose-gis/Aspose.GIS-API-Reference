---
title: "GeocentricSpatialReferenceSystem.GetAxis"
second_title: "Справочник API Aspose.GIS для .NET"
description: "GeocentricSpatialReferenceSystem метод. Получить ось, описывающую измерение"
type: docs
weight: 100
url: /ru/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/getaxis/
---
## GeocentricSpatialReferenceSystem.GetAxis method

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
* class [GeocentricSpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geocentricspatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


