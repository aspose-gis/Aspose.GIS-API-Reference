---
title: "Класс Projection"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.Projection. Представляет метод проекции с параметрами, который преобразует долготу и широту в x и y"
type: docs
weight: 4690
url: /ru/net/aspose.gis.spatialreferencing/projection/
---
## Projection class

Представляет метод проекции с параметрами, который преобразует (долготу, широту) в (x, y).

```csharp
public class Projection : IdentifiableObject
```

## Свойства

| Имя | Описание |
| --- | --- |
| [AngularParametersUnit](../../aspose.gis.spatialreferencing/projection/angularparametersunit/) { get; } | Единица, используемая для угловых параметров. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| [LinearParametersUnit](../../aspose.gis.spatialreferencing/projection/linearparametersunit/) { get; } | Единица, используемая для линейных параметров. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| [ParametersNames](../../aspose.gis.spatialreferencing/projection/parametersnames/) { get; } | Возвращает перечисляемую коллекцию имен параметров, переданных этой проекции |

## Методы

| Имя | Описание |
| --- | --- |
| [GetParameterValue](../../aspose.gis.spatialreferencing/projection/getparametervalue/)(string, ParameterType) | Получает параметр с указанным именем этой проекции. |
| [IsEquivalent](../../aspose.gis.spatialreferencing/projection/isequivalent/)(Projection) | Определяет, являются ли две проекции эквивалентными. Эквивалентные проекции отображают (долготу, широту) в (x, y) одинаковым способом. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [TryGetParameterValue](../../aspose.gis.spatialreferencing/projection/trygetparametervalue/)(string, ParameterType) | Получает параметр с указанным именем этой проекции. Если такого параметра нет, возвращает `null`. |

### См. также

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


