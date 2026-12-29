---
title: "Extent.Contains"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Extent. Καθορίζει εάν αυτό το εύρος περιέχει μια συντεταγμένη που ορίζεται από τα ορίσματα"
type: docs
weight: 120
url: /el/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Καθορίζει εάν αυτό το εύρος περιέχει μια συντεταγμένη που ορίζεται από τα ορίσματα.

```csharp
public bool Contains(double x, double y)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| x | Double | X της συντεταγμένης. |
| y | Double | Y της συντεταγμένης. |

### Τιμή επιστροφής

Τιμή, που υποδεικνύει εάν η συντεταγμένη βρίσκεται εντός του πλαισίου περιορισμού.

## Σχόλια

Οι συντεταγμένες που βρίσκονται στα όρια αυτού του [`Extent`](../) θεωρούνται ότι περιέχονται σε αυτό το [`Extent`](../).

### Δείτε επίσης

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Καθορίζει εάν αυτό το εύρος περιέχει το όρισμα.

```csharp
public bool Contains(Extent extent)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| εμβέλεια | Εμβέλεια | Άλλο εύρος. |

### Τιμή επιστροφής

Τιμή, που υποδεικνύει εάν αυτό το εύρος περιέχει το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του εύρους και του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

## Σχόλια

Οι συντεταγμένες που βρίσκονται στα όρια αυτού του [`Extent`](../) θεωρούνται ότι περιέχονται σε αυτό το [`Extent`](../). Για αυτόν τον λόγο, τα ίσα εύρη θεωρούνται ότι περιέχουν το ένα το άλλο.

### Δείτε επίσης

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Καθορίζει εάν αυτό το εύρος περιέχει το όρισμα.

```csharp
public bool Contains(IGeometry geometry)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| γεωμετρία | IGeometry | Μια γεωμετρία για δοκιμή περιεχομένου. |

### Τιμή επιστροφής

Τιμή, που υποδεικνύει εάν αυτό το εύρος περιέχει το όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτού του εύρους και του ορίσματος δεν είναι `null` και δεν είναι ίσα μεταξύ τους. |

## Σχόλια

Οι συντεταγμένες που βρίσκονται στα όρια αυτού του [`Extent`](../) θεωρούνται ότι περιέχονται σε αυτό το [`Extent`](../).

### Δείτε επίσης

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


