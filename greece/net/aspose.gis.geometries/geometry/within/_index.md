---
title: "Geometry.Within"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός ενός καθορισμένου εύρους"
type: docs
weight: 450
url: /el/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός ενός καθορισμένου εύρους.

```csharp
public bool Within(Extent extent)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| εμβέλεια | Εμβέλεια | Η εμβέλεια. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία βρίσκεται εντός του εύρους· `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Καθορίζει εάν αυτή η γεωμετρία βρίσκεται εντός μιας καθορισμένης γεωμετρίας.

```csharp
public bool Within(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία είναι "spatially within" μια άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε το [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει εάν μια γεωμετρία βρίσκεται εντός μιας άλλης με βάση το μήτρα τομής DE-9IM. Μια γεωμετρία είναι εντός μιας άλλης εάν η άλλη γεωμετρία περιέχει κάθε σημείο της γεωμετρίας και τα εσωτερικά των γεωμετριών τέμνονται. Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "T*F**F***");
```

Δείτε την OpenGIS Simple Features Specification για περισσότερες λεπτομέρειες σχετικά με το DE-9IM και τη σχέση "spatially within".

### Δείτε επίσης

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


