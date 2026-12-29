---
title: "Extent.Intersects"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Extent. Καθορίζει αν αυτό το εύρος τέμνει το όρισμα"
type: docs
weight: 190
url: /el/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Καθορίζει εάν αυτό το εύρος τέμνει το όρισμα.

```csharp
public bool Intersects(Extent extent)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| εμβέλεια | Εμβέλεια | Άλλο εύρος. |

### Τιμή επιστροφής

Τιμή, που υποδεικνύει αν αυτό το εύρος τέμνει το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του εύρους και του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

### Δείτε επίσης

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Καθορίζει εάν αυτό το εύρος τέμνει το όρισμα.

```csharp
public bool Intersects(IGeometry geometry)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γεωμετρία | IGeometry | Ένα γεωμετρικό σχήμα για δοκιμή τομής |

### Τιμή επιστροφής

Τιμή, που υποδεικνύει αν αυτό το εύρος τέμνει το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του εύρους και του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

### Δείτε επίσης

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


