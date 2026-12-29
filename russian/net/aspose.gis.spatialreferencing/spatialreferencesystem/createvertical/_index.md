---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Справочник API Aspose.GIS для .NET"
description: "SpatialReferenceSystem метод. Создать вертикальную SRS"
type: docs
weight: 390
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Создать вертикальную SRS.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя SRS. Если `null`. |
| verticalDatum | VerticalDatum | Datum, используемый в SRS. |
| verticalUnit | Unit | Единица, используемая в SRS. Если `null`, будет использована [`Meter`](../../unit/meter/). |
| verticalAxis | Ось | Ось с направлением "up" или "down", используемая в SRS. Если `null`, будет использована ось с направлением вверх. |
| идентификатор | Идентификатор | Идентификатор, который будет прикреплён к SRS. Прикрепление Идентификатора не изменит другие параметры SRS. От вас зависит обеспечить согласованность идентификатора и параметров SRS. |

### Возвращаемое значение

Новая вертикальная SRS.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | *verticalAxis* направление не является up или down. |
| ArgumentNullException | Некоторые обязательные параметры имеют значение null. |

### См. также

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


