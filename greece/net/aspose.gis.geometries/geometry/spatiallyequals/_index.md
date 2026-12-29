---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Καθορίζει εάν αυτή η γεωμετρία είναι χωρικά ίση με μια καθορισμένη γεωμετρία"
type: docs
weight: 370
url: /el/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Καθορίζει εάν αυτή η γεωμετρία είναι χωρικά ίση με μια καθορισμένη γεωμετρία.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία "spatially equals" στην καθορισμένη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε το [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει την ισότητα με βάση το μήτρα τομής DE-9IM. Δεν εξαρτάται από τη σειρά των στοιχείων (π.χ. σειρά των εσωτερικών δακτυλίων σε πολύγωνο), τιμές Z και M. Βασικά, ελέγχει ότι δύο γεωμετρίες καταλαμβάνουν τον ίδιο "χώρο" όταν προβάλλονται σε δισδιάστατο χώρο. Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "T*F**FFF*");
```

Δείτε την προδιαγραφή OpenGIS Simple Features για περισσότερες λεπτομέρειες σχετικά με το DE-9IM.

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


