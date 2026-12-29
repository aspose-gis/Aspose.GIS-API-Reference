---
title: "Класс VerticalSpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferencing.VerticalSpatialReferenceSystem класс. Вертикальная СРС — это одноразмерная СРС, описывающая координаты высоты"
type: docs
weight: 4760
url: /ru/net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/
---
## VerticalSpatialReferenceSystem class

Вертикальная СРС — это одноразмерная СРС, описывающая высотные координаты.

```csharp
public class VerticalSpatialReferenceSystem : SpatialReferenceSystem
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Возвращает эту СРС, преобразованную в [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Используйте [`IsCompound`](../spatialreferencesystem/iscompound/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Возвращает эту СРС, преобразованную в [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Возвращает эту СРС, преобразованную в [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Возвращает эту СРС, преобразованную в [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Возвращает эту СРС, преобразованную в [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| override [AsVertical](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/asvertical/) { get; } | Возвращает эту СРС. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/dimensionscount/) { get; } | Возвращает 1, так как вертикальная СРС всегда одноразмерна. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/geographicdatum/) { get; } | Выбрасывает InvalidOperationException, так как у вертикальной СРС нет географической датум. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasgeographicdatum/) { get; } | Возвращает `false`, так как у вертикальной СРС нет географической датум. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/hasprimemeridian/) { get; } | Возвращает `false`, так как у вертикальной СРС нет главного меридиана. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Возвращает, является ли эта СРС составной (объединением двух СРС). Следующие комбинации СРС в составной СРС считаются допустимыми: Geographic SRS + Vertical SRS, в этом случае тип составной СРС будет Geographic. Projected SRS + Vertical SRS, в этом случае тип составной СРС будет Projected. Если комбинация СРС отличается, тип составной СРС будет Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Возвращает, является ли эта СРС одиночной (не объединением двух СРС). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | То же, что и [`Validate`](../spatialreferencesystem/validate/), но не возвращает сообщение об ошибке. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/primemeridian/) { get; } | Выбрасывает InvalidOperationException, так как у вертикальной СРС нет главного меридиана. |
| override [Type](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/type/) { get; } | Возвращает Vertical. |
| [VerticalDatum](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticaldatum/) { get; } | Датум, используемый в этой СРС. |
| [VerticalUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/verticalunit/) { get; } | Единица измерения, используемая в этой СРС. |

## Методы

| Имя | Описание |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Возвращает представление этой СРС в виде строки WKT. Полученная строка WKT будет соответствовать спецификации OGC 01-009, обычно называемой "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getaxis/)(int) | Получить [`Axis`](../axis/), описывающий измерение. |
| override [GetUnit](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/getunit/)(int) | Получить [`Unit`](../unit/) измерения. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Определяет, эквивалентна ли эта СРС другой СРС. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/verticalspatialreferencesystem/validate/)(out string) | Определяет, является ли эта СРС действительной. См. [`Validate`](../spatialreferencesystem/validate/) для описания валидности. |

### См. также

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


