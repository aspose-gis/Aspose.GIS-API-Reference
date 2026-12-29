---
title: "Geometry.Covers"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Καθορίζει εάν αυτή η γεωμετρία καλύπτει μια καθορισμένη γεωμετρία"
type: docs
weight: 160
url: /el/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε το [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει εάν μια γεωμετρία καλύπτει μια άλλη με βάση το μήτρα τομής DE-9IM. Μια γεωμετρία καλύπτει μια άλλη, εάν η γεωμετρία περιέχει κάθε σημείο της άλλης γεωμετρίας. Αυτή η μέθοδος είναι παρόμοια με [`SpatiallyContains`](../../igeometry/spatiallycontains/), αλλά επιστρέφει `true` πιο συχνά, επειδή δεν διακρίνει μεταξύ εσωτερικών και οριακών σημείων. Έτσι, εάν η γεωμετρία A βρίσκεται στο όριο της γεωμετρίας B, το [`SpatiallyContains`](../../igeometry/spatiallycontains/) επιστρέφει `false`, ενώ αυτή η μέθοδος επιστρέφει `true`. Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Δείτε επίσης

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


