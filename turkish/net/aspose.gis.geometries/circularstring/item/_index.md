---
title: "CircularString.Item"
second_title: "Aspose.GIS for .NET API Referansı"
description: "CircularString özelliği. Belirtilen dizindeki IPoint'i alır veya ayarlar"
type: docs
weight: 90
url: /tr/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


