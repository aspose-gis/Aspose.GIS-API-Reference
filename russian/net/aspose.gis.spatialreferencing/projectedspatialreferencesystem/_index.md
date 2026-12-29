---
title: "Класс ProjectedSpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem класс. Проецируемая СРС является результатом применения проекции к географической СРС. Проецируемая СРС может быть двумерной или трехмерной. Если проецируемая СРС трехмерна, то она фактически представляет собой составную СРС, состоящую из двумерной проецируемой СРС и одномерной вертикальной СРС."
type: docs
weight: 4670
url: /ru/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Проектированная SRS является результатом применения проекции к географической SRS. Проектированная SRS может быть двумерной или трехмерной. Если проектированная SRS трехмерна, то она фактически является составной SRS, состоящей из двумерной проектированной SRS и одномерной вертикальной SRS.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Единица, используемая для угловых значений в этой СРС и для угловых параметров [`Projection`](./projection/). Соответствует угловой единице [`Base`](./base/). |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Возвращает эту СРС, преобразованную в [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Используйте [`IsCompound`](../spatialreferencesystem/iscompound/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Возвращает эту СРС, преобразованную в [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Возвращает эту СРС, преобразованную в [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Возвращает эту СРС, преобразованную в [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Вернуть это. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Возвращает эту СРС, преобразованную в [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Используйте [`Type`](../spatialreferencesystem/type/), чтобы узнать, возможна ли конверсия. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Порядок осей в этой СРС. Если эта СРС недействительна и имеет неправильные направления осей, возвращается Invalid. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | Географическая СРС, к которой была применена [`Projection`](./projection/) для получения этой СРС. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Возвращает количество измерений в этой СРС. Для проецируемой СРС это может быть: два — если это одиночная проецируемая СРС. три — если это составная СРС, которая состоит из одиночной двумерной проецируемой СРС и вертикальной СРС, добавляющей третье измерение. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Возвращает географический датум этой СРС. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Возвращает true, поскольку у проецируемой СРС всегда есть главный меридиан. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Возвращает true, поскольку у проецируемой СРС всегда есть главный меридиан. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Возвращает, является ли эта СРС составной (объединением двух СРС). Следующие комбинации СРС в составной СРС считаются допустимыми: Geographic SRS + Vertical SRS, в этом случае тип составной СРС будет Geographic. Projected SRS + Vertical SRS, в этом случае тип составной СРС будет Projected. Если комбинация СРС отличается, тип составной СРС будет Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Возвращает, является ли эта СРС одиночной (не объединением двух СРС). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | То же, что и [`Validate`](../spatialreferencesystem/validate/), но не возвращает сообщение об ошибке. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Единица, используемая для линейных размеров в этой СРС и для линейных параметров [`Projection`](./projection/). |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Возвращает главный меридиан этой СРС. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Проекция, применённая к [`Base`](./base/) для получения этой СРС. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Возвращает Projected. |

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


