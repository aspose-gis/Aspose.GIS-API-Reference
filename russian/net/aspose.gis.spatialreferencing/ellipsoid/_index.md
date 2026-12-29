---
title: "Класс Ellipsoid"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.Ellipsoid. Ellipsoid представляет эллипсоид, приближающий форму Земли"
type: docs
weight: 4520
url: /ru/net/aspose.gis.spatialreferencing/ellipsoid/
---
## Ellipsoid class

Эллипсоид представляет собой эллипсоид, который приближенно описывает землю.

```csharp
public class Ellipsoid : IdentifiableObject
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Ellipsoid](ellipsoid/)(string, double, double, Identifier) | Создаёт новый Ellipsoid. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Airy](../../aspose.gis.spatialreferencing/ellipsoid/airy/) { get; } | Эллипсоид Airy. |
| static [Grs80](../../aspose.gis.spatialreferencing/ellipsoid/grs80/) { get; } | Эллипсоид GRS 1980. |
| static [Wgs72](../../aspose.gis.spatialreferencing/ellipsoid/wgs72/) { get; } | Эллипсоид WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/ellipsoid/wgs84/) { get; } | Эллипсоид WGS 84. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| [InverseFlattening](../../aspose.gis.spatialreferencing/ellipsoid/inverseflattening/) { get; } | Обратное сплющивание эллипсоида. 0, если это сфера. |
| [IsSphere](../../aspose.gis.spatialreferencing/ellipsoid/issphere/) { get; } | Определяет, является ли этот эллипсоид сферой. |
| [IsValid](../../aspose.gis.spatialreferencing/ellipsoid/isvalid/) { get; } | Определяет, корректен ли эллипсоид: его большая полуось больше 0, а обратное сплющивание положительно или равно 0. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| [SemiMajorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semimajoraxis/) { get; } | Большая полуось эллипсоида. |
| [SemiMinorAxis](../../aspose.gis.spatialreferencing/ellipsoid/semiminoraxis/) { get; } | Малая полуось эллипсоида. Совпадает с большой полуосью, если это сфера. |

## Методы

| Имя | Описание |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid) | Определяет, эквивалентны ли два эллипсоида. Если эллипсоид A эквивалентен эллипсоиду B, то у них одинаковая большая полуось и обратное сплющивание. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/ellipsoid/isequivalent/)(Ellipsoid, Ellipsoid) | Определяет, эквивалентны ли два эллипсоида. Если эллипсоид A эквивалентен эллипсоиду B, то у них одинаковая большая полуось и обратное сплющивание. |

### См. также

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


