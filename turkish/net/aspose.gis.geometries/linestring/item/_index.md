---
title: "LineString.Item"
second_title: "Aspose.GIS for .NET API Referansı"
description: "LineString özelliği. Belirtilen indeksteki IPoint'i alır veya ayarlar"
type: docs
weight: 80
url: /tr/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Belirtilen indeksteki [`IPoint`](../../ipoint/) alır veya ayarlar.

```csharp
public IPoint this[int index] { get; set; }
```

| Parametre | Açıklama |
| --- | --- |
| indeks | İndeks. |

### Property Value

İlgili [`IPoint`](../../ipoint/).

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | İndeks aralık dışında. |
| ArgumentNullException | Değer `null`. |
| ArgumentException | Nokta boş. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)` bu geometri için ve argümanın `[`SpatialReferenceSystem`](../spatialreferencesystem/)` ikisi de `null` değil ve birbirine eşit değil. |

### Ayrıca Bakınız

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


