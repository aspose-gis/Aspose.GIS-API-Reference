---
title: "LineString.Item"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство LineString. Получает или задает объект IPoint по указанному индексу"
type: docs
weight: 80
url: /ru/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Получает или задает [`IPoint`](../../ipoint/) по указанному индексу.

```csharp
public IPoint this[int index] { get; set; }
```

| Параметр | Описание |
| --- | --- |
| индекс | Индекс. |

### Property Value

Объект [`IPoint`](../../ipoint/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Индекс выходит за пределы диапазона. |
| ArgumentNullException | Значение равно `null`. |
| ArgumentException | Точка пуста. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) этой геометрии и [`SpatialReferenceSystem`](../spatialreferencesystem/) аргумента оба не `null` и не равны друг другу.` |

### См. также

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


