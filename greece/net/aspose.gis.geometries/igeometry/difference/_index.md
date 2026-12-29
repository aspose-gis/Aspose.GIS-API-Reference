---
title: "IGeometry.Difference"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος IGeometry. Αφαιρεί μια καθορισμένη γεωμετρία από αυτήν τη γεωμετρία"
type: docs
weight: 170
url: /el/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

Αφαιρεί μια καθορισμένη γεωμετρία από αυτή τη γεωμετρία.

```csharp
public IGeometry Difference(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία προς αφαίρεση. |

### Τιμή επιστροφής

Μια γεωμετρία που αντιπροσωπεύει τη διαφορά μεταξύ αυτής της γεωμετρίας και ενός ορίσματος. Η γεωμετρία αποτελέσματος περιέχει σύνολο σημείων που υπάρχουν σε αυτή τη γεωμετρία αλλά δεν υπάρχουν στο όρισμα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | *other* είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


