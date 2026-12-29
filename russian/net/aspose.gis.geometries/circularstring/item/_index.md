---
title: "CircularString.Item"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство CircularString. Получает или задает IPoint по указанному индексу"
type: docs
weight: 90
url: /ru/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


