---
title: "Класс SpatialReferenceSystem"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.SpatialReferencing.SpatialReferenceSystem. Система пространственных ссылок сопоставляет координаты с местоположениями на Земле. Существуют разные типы SRS, см. Type. Кроме того, если тип SRS — Geographic или Projected, SRS может быть составной или одиночной, см. IsCompound."
type: docs
weight: 4700
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystem/
---
## SpatialReferenceSystem class

Система пространственных ссылок сопоставляет координаты с местоположениями на Земле. Существуют разные типы SRS, см. [`Type`](./type/). Кроме того, если тип SRS — Geographic или Projected, SRS может быть составной или одиночной, см. [`IsCompound`](./iscompound/).

```csharp
public abstract class SpatialReferenceSystem : IdentifiableObject
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Возвращает эту SRS, преобразованную в [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Используйте [`IsCompound`](./iscompound/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Возвращает эту SRS, преобразованную в [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Используйте [`Type`](./type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Возвращает эту SRS, преобразованную в [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Используйте [`Type`](./type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Возвращает эту SRS, преобразованную в [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Используйте [`Type`](./type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Возвращает эту SRS, преобразованную в [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Используйте [`Type`](./type/), чтобы узнать, возможна ли конверсия. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Возвращает эту SRS, преобразованную в [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Используйте [`Type`](./type/), чтобы узнать, возможна ли конверсия. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/spatialreferencesystem/dimensionscount/) { get; } | Возвращает количество измерений в этой SRS. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Если идентификатор этого объекта является EPSG‑идентификатором, возвращает его код. В противном случае возвращает -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Возвращает географический датум этой СРС. |
| abstract [HasGeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasgeographicdatum/) { get; } | Определяет, имеет ли эта SRS географический датум. Это верно для любой географической, проецируемой и геоцентрической SRS. |
| abstract [HasPrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/hasprimemeridian/) { get; } | Возвращает, имеет ли эта SRS главный меридиан. Это верно для любой географической, проецируемой и геоцентрической SRS. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Идентификатор этого идентифицируемого объекта. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Возвращает, является ли эта СРС составной (объединением двух СРС). Следующие комбинации СРС в составной СРС считаются допустимыми: Geographic SRS + Vertical SRS, в этом случае тип составной СРС будет Geographic. Projected SRS + Vertical SRS, в этом случае тип составной СРС будет Projected. Если комбинация СРС отличается, тип составной СРС будет Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Возвращает, является ли эта СРС одиночной (не объединением двух СРС). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | То же, что и [`Validate`](./validate/), но не возвращать сообщение об ошибке. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Имя этого объекта. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Возвращает главный меридиан этой СРС. |
| abstract [Type](../../aspose.gis.spatialreferencing/spatialreferencesystem/type/) { get; } | Получает тип этой SRS, см. [`SpatialReferenceSystemType`](../spatialreferencesystemtype/). |
| static [Etrs89](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89/) { get; } | ETRS 89 (EPSG:4258) пространственная система координат. |
| static [Etrs89LambertAzimuthalEqualArea](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertazimuthalequalarea/) { get; } | ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035) пространственная система координат. |
| static [Etrs89LambertConformalConic](../../aspose.gis.spatialreferencing/spatialreferencesystem/etrs89lambertconformalconic/) { get; } | ETRS 89 / Lambert Conformal Conic (EPSG:3034) пространственная система координат. |
| static [Nad83](../../aspose.gis.spatialreferencing/spatialreferencesystem/nad83/) { get; } | NAD 83 (EPSG:4269) пространственная система координат. |
| static [Osgb36](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36/) { get; } | OSGB 36 (EPSG:4277) пространственная система координат. |
| static [Osgb36BritishNationalGrid](../../aspose.gis.spatialreferencing/spatialreferencesystem/osgb36britishnationalgrid/) { get; } | OSGB 36 / British National Grid (EPSG:27700) пространственная система координат. |
| static [WebMercator](../../aspose.gis.spatialreferencing/spatialreferencesystem/webmercator/) { get; } | Web Mercator (EPSG:3857) пространственная система координат. |
| static [Wgs72](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs72/) { get; } | WGS 72 (EPSG:4322) пространственная система координат. |
| static [Wgs84](../../aspose.gis.spatialreferencing/spatialreferencesystem/wgs84/) { get; } | WGS 84 (EPSG:4326) пространственная система координат. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/)(int) | Создать пространственную систему координат на основе указанного кода EPSG. |
| static [CreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/)(string) | Создает новый `SpatialReferenceSystem` на основе строки WKT (Well-Known Text). |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Возвращает представление этой СРС в виде строки WKT. Полученная строка WKT будет соответствовать спецификации OGC 01-009, обычно называемой "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Получить [`Axis`](../axis/), описывающий измерение. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Получить [`Unit`](../unit/) измерения. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Определяет, эквивалентна ли эта СРС другой СРС. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Создаёт преобразование из этой `SpatialReferenceSystem` в другую `SpatialReferenceSystem`. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Определить, является ли эта СРС действительной. |
| static [CreateCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/)(string, SpatialReferenceSystem, SpatialReferenceSystem, Identifier) | Создать составную SRS. |
| static [CreateGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeocentric/)(GeocentricSpatialReferenceSystemParameters, Identifier) | Создать геоцентрическую SRS из пользовательских параметров. |
| static [CreateGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/creategeographic/)(GeographicSpatialReferenceSystemParameters, Identifier) | Создать географическую SRS из пользовательских параметров. |
| static [CreateLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/)(string, LocalDatum, Unit, ICollection&lt;Axis&gt;, Identifier) | Создать локальную пространственную систему координат. |
| static [CreateProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/)(ProjectedSpatialReferenceSystemParameters, Identifier) | Создать проекционную SRS из пользовательских параметров. |
| static [CreateVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/)(string, VerticalDatum, Unit, Axis, Identifier) | Создать вертикальную SRS. |
| static [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem, SpatialReferenceSystem) | Определяет, эквивалентны ли две SRS. Одни и те же координаты эквивалентных SRS соответствуют одному и тому же месту на Земле. Некоторые параметры эквивалентных SRS могут различаться, например [`Name`](../identifiableobject/name/). |
| static [TryCreateFromEpsg](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/)(int, out SpatialReferenceSystem) | Создать пространственную систему координат на основе указанного кода EPSG. |
| static [TryCreateFromWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromwkt/)(string, out SpatialReferenceSystem) | Создает новый `SpatialReferenceSystem` на основе строки WKT (Well-Known Text). |

### См. также

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


