---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος IGeometry. Υπολογίζει την ελάχιστη απόσταση μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας"
type: docs
weight: 230
url: /el/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

Υπολογίζει την ελάχιστη απόσταση μεταξύ αυτής της γεωμετρίας και μιας καθορισμένης γεωμετρίας.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| άλλο | IGeometry | Μια γεωμετρία για την οποία θα βρεθεί η απόσταση. |

### Τιμή επιστροφής

Εάν και οι δύο γεωμετρίες δεν είναι [`IsEmpty`](../isempty/) - υπολογίζεται η απόσταση μεταξύ των πλησιέστερων σημείων των γεωμετριών. Εάν τουλάχιστον μία γεωμετρία είναι κενή, επιστρέφεται -1.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) των γεωμετριών δεν είναι ισοδύναμα. Μπορείτε να χρησιμοποιήσετε [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) για να μετατρέψετε τις γεωμετρίες στο ίδιο σύστημα αναφοράς χώρου. |

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


