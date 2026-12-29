---
title: "CircularString.Item"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "CircularString ιδιότητα. Λαμβάνει ή ορίζει το IPoint στο καθορισμένο δείκτη"
type: docs
weight: 90
url: /el/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


