---
title: "Geometry.Intersects"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Καθορίζει εάν αυτή η γεωμετρία τέμνει μια καθορισμένη εμβέλεια."
type: docs
weight: 280
url: /el/net/aspose.gis.geometries/geometry/intersects/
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
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε το [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
!this.Disjoint(other);
```

Αυτή είναι η άρνηση του [`Disjoint`](../../igeometry/disjoint/). Δείτε το [`Disjoint`](../../igeometry/disjoint/) για περισσότερες λεπτομέρειες.

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


