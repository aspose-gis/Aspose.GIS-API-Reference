---
title: "Geometry.Difference"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Αφαιρεί μια καθορισμένη γεωμετρία από αυτή τη γεωμετρία"
type: docs
weight: 180
url: /el/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε το [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


