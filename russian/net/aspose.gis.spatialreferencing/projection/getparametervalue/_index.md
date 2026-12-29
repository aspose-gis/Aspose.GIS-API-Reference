---
title: "Projection.GetParameterValue"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Projection. Получает параметр с указанным именем этой проекции"
type: docs
weight: 40
url: /ru/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

Получает параметр с указанным именем этой проекции.

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя параметра. |
| type | ParameterType | Тип параметра. Определяет коэффициент единицы, который будет применён: если тип Linear, то будет применён [`LinearParametersUnit`](../linearparametersunit/) и результат будет в метрах. если тип Angular, то будет применён [`AngularParametersUnit`](../angularparametersunit/) и результат будет в радианах. если тип Other, значение параметра будет возвращено «как есть». |

### Возвращаемое значение

Параметр с указанным именем.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен null. |
| InvalidOperationException | Параметр с таким именем не найден. |

### См. также

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


