---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Καθορίζει εάν αυτή η γεωμετρία τέμνει ένα καθορισμένο εύρος"
type: docs
weight: 270
url: /el/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

Καθορίζει εάν αυτή η γεωμετρία τέμνει ένα καθορισμένο εύρος.

```csharp
public bool Intersects(Extent extent)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| εμβέλεια | Εμβέλεια | Η εμβέλεια. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία τέμνει το εύρος· `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία τέμνονται.

```csharp
public bool Intersects(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία "χωρικά τέμνει" άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
!this.Disjoint(other);
```

Αυτή είναι η άρνηση του [`Disjoint`](../disjoint/). Δείτε το [`Disjoint`](../disjoint/) για περισσότερες λεπτομέρειες.

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


