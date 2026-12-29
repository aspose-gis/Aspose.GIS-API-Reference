---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Καθορίζει εάν αυτή η γεωμετρία επικαλύπτεται με μια καθορισμένη γεωμετρία"
type: docs
weight: 290
url: /el/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Καθορίζει εάν αυτή η γεωμετρία επικαλύπτεται με μια καθορισμένη γεωμετρία.

```csharp
public bool Overlaps(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία "spatially overlaps" άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε το [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει εάν οι γεωμετρίες επικαλύπτονται σύμφωνα με το μήτρα τομής DE-9IM. Δύο γεωμετρίες επικαλύπτονται εάν έχουν κάποια αλλά όχι όλα τα εσωτερικά σημεία κοινά και η τομή των γεωμετριών έχει την ίδια διάσταση με τις ίδιες τις γεωμετρίες. Για δύο γεωμετρίες Point ή δύο γεωμετρίες Surface αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "T*T***T**");
```

Για δύο γεωμετρίες Line αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "1*T***T**");
```

Για δύο γεωμετρίες με μη ίση [`Dimension`](../../igeometry/dimension/) αυτή η μέθοδος πάντα επιστρέφει `false`. Δείτε την OpenGIS Simple Features Specification για περισσότερες λεπτομέρειες σχετικά με το DE-9IM και τη σχέση "spatially overlaps".

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


