---
title: "Класс GeographicDatum"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.GeographicDatum. Географический датум связывает долготу и широту с конкретным местом на Земле"
type: docs
weight: 4570
url: /ru/net/aspose.gis.spatialreferencing/geographicdatum/
---
## GeographicDatum class

Географический датум связывает долготу и широту с конкретным местом на Земле.

```csharp
public class GeographicDatum : IdentifiableObject
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [GeographicDatum](geographicdatum/)(string, Ellipsoid, BursaWolfParameters, Identifier) | Создаёт новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Etrs89](../../aspose.gis.spatialreferencing/geographicdatum/etrs89/) { get; } | Датум ETRS 89. |
| static [Nad83](../../aspose.gis.spatialreferencing/geographicdatum/nad83/) { get; } | Датум NAD 83. |
| static [Osgb36](../../aspose.gis.spatialreferencing/geographicdatum/osgb36/) { get; } | Датум OSGB 1936. |
| static [Wgs72](../../aspose.gis.spatialreferencing/geographicdatum/wgs72/) { get; } | Датум WGS 72. |
| static [Wgs84](../../aspose.gis.spatialreferencing/geographicdatum/wgs84/) { get; } | Датум WGS 84. |
| [Ellipsoid](../../aspose.gis.spatialreferencing/geographicdatum/ellipsoid/) { get; } | Эллипсоид, используемый в этом датуме для приближения Земли. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| [ToWgs84Parameters](../../aspose.gis.spatialreferencing/geographicdatum/towgs84parameters/) { get; } | BursaWolfParamters, которые могут быть использованы для преобразования координат в этом датуме в координаты датума WGS84. |

## Методы

| Имя | Описание |
| --- | --- |
| [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum) | Определяет, являются ли два датума эквивалентными. Одни и те же координаты эквивалентных датумов соответствуют одному и тому же месту на Земле. Некоторые параметры эквивалентных датумов могут различаться, например [`Name`](../identifiableobject/name/). |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/geographicdatum/isequivalent/)(GeographicDatum, GeographicDatum) | Определяет, являются ли два датума эквивалентными. Одни и те же координаты эквивалентных датумов соответствуют одному и тому же месту на Земле. Некоторые параметры эквивалентных датумов могут различаться, например [`Name`](../identifiableobject/name/). |

### См. также

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


