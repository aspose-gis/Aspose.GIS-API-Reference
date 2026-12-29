---
title: "Projection.TryGetParameterValue"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Projection. Получает параметр с указанным именем этой проекции. Если такого параметра нет, возвращает null"
type: docs
weight: 60
url: /ru/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

Получает параметр с указанным именем этой проекции. Если такого параметра нет, возвращает `null`.

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя параметра. |
| type | ParameterType | Тип параметра. Определяет коэффициент единицы, который будет применён: если тип Linear, то будет применён [`LinearParametersUnit`](../linearparametersunit/) и результат будет в метрах. если тип Angular, то будет применён [`AngularParametersUnit`](../angularparametersunit/) и результат будет в радианах. если тип Other, значение параметра будет возвращено «как есть». |

### Возвращаемое значение

Параметр с указанным именем или `null`, если он отсутствует.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен null. |

### См. также

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


