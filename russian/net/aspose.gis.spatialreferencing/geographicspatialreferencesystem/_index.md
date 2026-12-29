---
title: "Класс GeographicSpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. Географическая СКП — это СКП, основанная на долготе и широте. Географическая СКП может быть двумерной или трехмерной. Если географическая СКП трехмерна, то она фактически является составной СКП, состоящей из двумерной СКП и вертикальной СКП."
type: docs
weight: 4580
url: /ru/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Географическая SRS — это SRS, основанная на долготе и широте. Географическая SRS может быть двумерной или трехмерной. Если географическая SRS трехмерна, то она фактически является составной SRS, состоящей из двумерной SRS и вертикальной SRS.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Единица, используемая для угловых измерений, в этой СКП. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Возвращает эту СРС, преобразованную в [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Используйте [`IsCompound`](../spatialreferencesystem/iscompound/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Возвращает эту СРС, преобразованную в [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Возвращает текущий объект. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Возвращает эту СРС, преобразованную в [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Возвращает эту СРС, преобразованную в [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Возвращает эту СРС, преобразованную в [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Порядок осей в этой СРС. Если эта СРС недействительна и имеет неправильные направления осей, возвращается Invalid. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Возвращает количество измерений в этой СКП. Для географической СКП это может быть: два — если это одиночная географическая СКП. три — если это составная СКП, состоящая из одиночной двумерной географической СКП и вертикальной СКП, добавляющей третье измерение. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Возвращает географический датум этой СРС. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Возвращает `true`, поскольку у географической СКП всегда есть основной меридиан. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Возвращает `true`, поскольку у географической СКП всегда есть основной меридиан. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Возвращает, является ли эта СРС составной (объединением двух СРС). Следующие комбинации СРС в составной СРС считаются допустимыми: Geographic SRS + Vertical SRS, в этом случае тип составной СРС будет Geographic. Projected SRS + Vertical SRS, в этом случае тип составной СРС будет Projected. Если комбинация СРС отличается, тип составной СРС будет Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Возвращает, является ли эта СРС одиночной (не объединением двух СРС). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | То же, что и [`Validate`](../spatialreferencesystem/validate/), но не возвращает сообщение об ошибке. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Возвращает главный меридиан этой СРС. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Возвращает Geographic. |

## Методы

| Имя | Описание |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Возвращает представление этой СРС в виде строки WKT. Полученная строка WKT будет соответствовать спецификации OGC 01-009, обычно называемой "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Получить [`Axis`](../axis/), описывающий измерение. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Получить [`Unit`](../unit/) измерения. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Определяет, эквивалентна ли эта СРС другой СРС. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Определить, является ли эта СРС действительной. |

### См. также

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


