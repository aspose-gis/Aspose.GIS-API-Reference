---
title: "Перечисление SpatialReferenceSystemType"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Представляет тип пространственной системы координат"
type: docs
weight: 4720
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Представляет тип пространственной системы координат.

```csharp
public enum SpatialReferenceSystemType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| Unknown | `0` | Значение по умолчанию. Может быть возвращено из [`Type`](../spatialreferencesystem/type/), если это составная СК с недопустимой комбинацией базовых СК. См. [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Географическая СК основана на угловой долготе и угловой широте. Географическую СК можно преобразовать в [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) с помощью метода [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | Геоцентрическая СК — это трёхмерная декартова СК с началом в центре Земли. Геоцентрическую СК можно преобразовать в [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) с помощью метода [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | Проекционная СК основана на линейных X и Y. Это результат применения проекции к географической СК. Проекционную СК можно преобразовать в [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) с помощью метода [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | Вертикальная СК описывает линейную координату высоты. Вертикальную СК можно преобразовать в [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) с помощью метода [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | Локальная СК связывает координаты с некоторым объектом, отличным от Земли. Локальную СК можно преобразовать в [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) с помощью метода [`AsLocal`](../spatialreferencesystem/aslocal/). |

### См. также

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


