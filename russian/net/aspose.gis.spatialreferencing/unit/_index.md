---
title: "Класс Unit"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferencing.Unit class. Представляет единицу измерения"
type: docs
weight: 4740
url: /ru/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Представляет единицу измерения.

```csharp
public class Unit : IdentifiableObject
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Создать новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Получить единицу, представляющую градусы. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Получить единицу, представляющую метры. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Получить единицу, представляющую радианы. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Коэффициент к метру, если это единица длины, коэффициент к радиану, если это единица угла. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |

## Методы

| Имя | Описание |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Преобразует аргумент в единицу, описанную этим экземпляром. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Преобразует аргумент из единицы, описанной этим экземпляром, в радианы или метры. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |

### См. также

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


