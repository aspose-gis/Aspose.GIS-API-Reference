---
title: "IGeometry.Crosses"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος IGeometry. Καθορίζει αν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία τέμνονται"
type: docs
weight: 160
url: /el/net/aspose.gis.geometries/igeometry/crosses/
---
## IGeometry.Crosses method

Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία διασχίζουν.

```csharp
public bool Crosses(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία "διασχίζει χωρικά" μια άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει εάν οι γεωμετρίες διασχίζουν μεταξύ τους σύμφωνα με τη μήτρα τομής DE-9IM. Δύο γεωμετρίες διασχίζουν η μία την άλλη εάν έχουν κάποια αλλά όχι όλα τα εσωτερικά σημεία κοινά και η διάσταση της τομής είναι μικρότερη από τη διάσταση τουλάχιστον μιας από τις γεωμετρίες. Δηλαδή: δύο [`LineString`](../../linestring/) διασχίζουν, εάν σχηματίζουν το γράμμα 'X', ένα LineString και ένα [`Polygon`](../../polygon/) διασχίζουν εάν το LineString περνά μέσα από το εσωτερικό ενός Polygon. Δείτε την OpenGIS Simple Features Specification για περισσότερες λεπτομέρειες σχετικά με το DE-9IM και τη σχέση "spatially crosses".

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


