---
title: "Класс CompoundSpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem. Составная СК объединяет две базовые СК, ни одна из которых не может быть составной"
type: docs
weight: 4510
url: /ru/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

Составная SRS объединяет две базовые SRS, ни одна из которых не может быть составной.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Свойства

| Имя | Описание |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Вернуть это. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Возвращает эту СРС, преобразованную в [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Возвращает географическое представление этой СК. Если эта составная СК действительно представляет географическую СК, результат будет трёхмерной географической СК (с измерениями долготы, широты и высоты). В противном случае будет выброшено исключение. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Возвращает эту СРС, преобразованную в [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Возвращает проекционное представление этой СК. Если эта составная СК действительно представляет проекционную СК, результат будет трёхмерной проекционной СК (с измерениями X, Y и высоты). В противном случае будет выброшено исключение. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Возвращает эту СРС, преобразованную в [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Количество измерений. Для составной СК это сумма количества измерений базовых СК. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Возвращает географический датум этой СК. Если и у [`Head`](./head/), и у [`Tail`](./tail/) есть географический датум — возвращается географический датум head. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Составная СК имеет географический датум, если любой из базовых СК имеет географический датум. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Составная СК имеет главный меридиан, если любой из базовых СК имеет главный меридиан. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | Первая базовая СК. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | Возвращает `true`. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Возвращает, является ли эта СРС одиночной (не объединением двух СРС). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | То же, что и [`Validate`](../spatialreferencesystem/validate/), но не возвращает сообщение об ошибке. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Возвращает главный меридиан этой СК. Если и у [`Head`](./head/), и у [`Tail`](./tail/) есть главный меридиан — возвращается главный меридиан head. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | Вторая базовая СК. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Тип этой составной СК. Может быть Geographic, если эта составная СК представляет комбинацию географической и вертикальной СК, или Projected, если эта составная СК представляет комбинацию проекционной и вертикальной СК. |

## Методы

| Имя | Описание |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Возвращает представление этой СРС в виде строки WKT. Полученная строка WKT будет соответствовать спецификации OGC 01-009, обычно называемой "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Получить [`Axis`](../axis/), описывающий измерение. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Получить [`Unit`](../unit/) измерения. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Определяет, эквивалентна ли эта СРС другой СРС. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Определяет, является ли эта СРС действительной. См. [`Validate`](../spatialreferencesystem/validate/) для описания валидности. |

### См. также

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


