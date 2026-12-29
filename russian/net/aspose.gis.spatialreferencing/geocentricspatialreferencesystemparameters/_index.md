---
title: "Класс GeocentricSpatialReferenceSystemParameters"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.GeocentricSpatialReferenceSystemParameters. Параметры для создания геоцентрической СКП. Параметры имеют разумные значения по умолчанию, поэтому вам потребуется задать только некоторые из них. Если вы присвоите любой параметр null, будет использовано значение по умолчанию."
type: docs
weight: 4550
url: /ru/net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/
---
## GeocentricSpatialReferenceSystemParameters class

Параметры для создания геоцентрической SRS. Параметры имеют разумные значения по умолчанию, поэтому вам потребуется задать только некоторые из них. Если вы присвоите `null` любому параметру, будет использовано значение по умолчанию.

```csharp
public class GeocentricSpatialReferenceSystemParameters
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GeocentricSpatialReferenceSystemParameters](geocentricspatialreferencesystemparameters/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/axisesorder/) { get; set; } | Порядок осей. По умолчанию XYZ. |
| [Datum](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/datum/) { get; set; } | Датум геоцентрической СКП. По умолчанию [`Wgs84`](../geographicdatum/wgs84/). |
| [LinearUnit](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/linearunit/) { get; set; } | Единицы измерения, используемые в этой СКП. По умолчанию [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/name/) { get; set; } | Название геоцентрической СКП. По умолчанию "Unnamed". |
| [PrimeMeridian](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/primemeridian/) { get; set; } | Главный меридиан этой СКП. По умолчанию [`Greenwich`](../primemeridian/greenwich/). |
| [XAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/xaxis/) { get; set; } | Ось геоцентрической СКП, описывающая измерение 'X' (ось, указывающая на главный меридиан). |
| [YAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/yaxis/) { get; set; } | Ось геоцентрической СКП, описывающая измерение 'Y' (ось, указывающая влево или вправо от оси X на экваториальной плоскости). По умолчанию ось с направлением на восток. |
| [ZAxis](../../aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters/zaxis/) { get; set; } | Ось геоцентрической СКП, описывающая измерение 'Z' (ось, указывающая на северный или южный полюс). По умолчанию ось с направлением на север. |

### См. также

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


