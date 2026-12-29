---
title: "IGeometry.CoveredBy"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Καθορίζει εάν αυτή η γεωμετρία καλύπτεται από μια καθορισμένη γεωμετρία"
type: docs
weight: 140
url: /el/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

Καθορίζει εάν αυτή η γεωμετρία καλύπτεται από μια καθορισμένη γεωμετρία.

```csharp
public bool CoveredBy(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία "χωρικά καλύπτεται από" άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει εάν μια γεωμετρία καλύπτεται από άλλη με βάση το μήτρα τομής DE-9IM. Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
other.Covers(this);
```

### Δείτε επίσης

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


