---
title: "Extent.Grow"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Extent μέθοδος. Αυξάνει αυτό το εύρος ώστε να περιλαμβάνει το όρισμα"
type: docs
weight: 160
url: /el/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Μεγαλώνει αυτό το εύρος ώστε να περιλαμβάνει το όρισμα.

```csharp
public void Grow(Extent extent)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| εμβέλεια | Εμβέλεια | Άλλο εύρος. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του εύρους και του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

## Σχόλια

Αν το [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του SRS είναι `null`, τότε ενημερώνεται με το SRS του ορίσματος.

### Δείτε επίσης

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Μεγαλώνει αυτό το εύρος ώστε να περιλαμβάνει το καθορισμένο σημείο.

```csharp
public void Grow(double x, double y)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | Double | Συντεταγμένη X για να συμπεριληφθεί. |
| y | Double | Συντεταγμένη Y για να συμπεριληφθεί. |

### Δείτε επίσης

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


