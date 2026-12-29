---
title: "LineString.Item"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "LineString ιδιότητα. Λαμβάνει ή ορίζει το IPoint στο καθορισμένο δείκτη"
type: docs
weight: 80
url: /el/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Λαμβάνει ή ορίζει το [`IPoint`](../../ipoint/) στο καθορισμένο δείκτη.

```csharp
public IPoint this[int index] { get; set; }
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| δείκτης | Ο δείκτης. |

### Property Value

Το [`IPoint`](../../ipoint/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο δείκτης είναι εκτός εύρους. |
| ArgumentNullException | Η τιμή είναι `null`. |
| ArgumentException | Το σημείο είναι κενό. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) αυτού του γεωμετρικού αντικειμένου και [`SpatialReferenceSystem`](../spatialreferencesystem/) του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

### Δείτε επίσης

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


