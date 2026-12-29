---
title: "IGeometry.Touches"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Καθορίζει αν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία αγγίζουν"
type: docs
weight: 360
url: /el/net/aspose.gis.geometries/igeometry/touches/
---
## IGeometry.Touches method

Καθορίζει εάν αυτή η γεωμετρία και μια καθορισμένη γεωμετρία αγγίζουν.

```csharp
public bool Touches(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία. |

### Τιμή επιστροφής

`true` εάν αυτή η γεωμετρία είναι "spatially touches" μια άλλη γεωμετρία. `false` διαφορετικά.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Μία από τις γεωμετρίες είναι άκυρη με τέτοιο τρόπο ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

## Σχόλια

Αυτή η μέθοδος ελέγχει εάν τα γεωμετρικά αντικείμενα αγγίζουν το ένα το άλλο με βάση το μήτρα τομής DE-9IM. Δύο γεωμετρικά αντικείμενα αγγίζουν το ένα το άλλο εάν έχουν τουλάχιστον ένα κοινό σημείο σύνορου, αλλά κανένα εσωτερικό σημείο. Δηλαδή: δύο [`LineString`](../../linestring/) αγγίζουν το ένα το άλλο εάν μοιράζονται ένα άκρο, αλλά δεν μοιράζονται τμήμα, δύο πολύγωνα αγγίζουν το ένα το άλλο εάν μοιράζονται μέρος του εξωτερικού ή εσωτερικού δακτυλίου, αλλά τα εσωτερικά τους δεν επικαλύπτονται. Αυτή η μέθοδος είναι ισοδύναμη με:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Δείτε την προδιαγραφή OpenGIS Simple Features για περισσότερες λεπτομέρειες σχετικά με το DE-9IM και τη σχέση "spatially touches".

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


