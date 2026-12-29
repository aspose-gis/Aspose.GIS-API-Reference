---
title: "GeographicDatum.GeographicDatum"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Конструктор GeographicDatum. Создаёт новый экземпляр"
type: docs
weight: 10
url: /ru/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Создаёт новый экземпляр.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя этого датума. |
| эллипсоид | Ellipsoid | Эллипсоид этого датума. Не может быть null. |
| toWgs84Parameters | BursaWolfParameters | Параметры, которые могут быть переданы формуле bursa wolf, для преобразования координат в этом датуме в координаты датумa WGS84. Если этот датум близок к WGS84 и преобразование не требуется, передайте параметры bursa wolf со всеми значениями, установленными в 0. Если null, ToWgs84 будет установлен в параметры [`IsNull`](../../bursawolfparameters/isnull/). |
| идентификатор | Идентификатор | Идентификатор этого датума. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Эллипсоид равен null. |

### См. также

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


