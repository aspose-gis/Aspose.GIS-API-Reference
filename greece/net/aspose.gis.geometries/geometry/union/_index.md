---
title: "Geometry.Union"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Ενώνει αυτή τη γεωμετρία με μια καθορισμένη γεωμετρία"
type: docs
weight: 440
url: /el/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

Ενώνει αυτή τη γεωμετρία και μια καθορισμένη γεωμετρία.

```csharp
public IGeometry Union(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία για ένωση με. |

### Τιμή επιστροφής

Μια γεωμετρία που αντιπροσωπεύει μια ένωση αυτής της γεωμετρίας και ενός ορίσματος. Η γεωμετρία αποτελέσματος περιέχει σύνολο σημείων που εμφανίζονται σε αυτή τη γεωμετρία ή σε ένα όρισμα.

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


