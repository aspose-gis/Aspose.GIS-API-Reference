---
title: "IGeometry.Covers"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Καθορίζει αν αυτή η γεωμετρία καλύπτει μια καθορισμένη γεωμετρία"
type: docs
weight: 150
url: /el/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

Καθορίζει εάν αυτή η γεωμετρία καλύπτει μια καθορισμένη γεωμετρία.

```csharp
public bool Covers(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία είναι "spatially covers" μια άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει αν μια γεωμετρία καλύπτει μια άλλη με βάση το μήτρα τομής DE-9IM. Μια γεωμετρία καλύπτει μια άλλη, εάν η γεωμετρία περιέχει κάθε σημείο της άλλης γεωμετρίας. Αυτή η μέθοδος είναι παρόμοια με [`SpatiallyContains`](../spatiallycontains/), αλλά επιστρέφει `true` πιο συχνά, επειδή δεν διακρίνει μεταξύ εσωτερικών και οριακών σημείων. Έτσι, αν η γεωμετρία A βρίσκεται στο όριο της γεωμετρίας B, το [`SpatiallyContains`](../spatiallycontains/) επιστρέφει `false`, ενώ αυτή η μέθοδος επιστρέφει `true`. Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Δείτε επίσης

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


