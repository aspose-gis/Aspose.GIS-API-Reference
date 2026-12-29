---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "SpatialReferenceSystem μέθοδος. Δημιουργεί κάθετο SRS"
type: docs
weight: 390
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Δημιουργήστε κατακόρυφο SRS.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του SRS. Εάν `null`. |
| verticalDatum | VerticalDatum | Το Datum που θα χρησιμοποιηθεί στο SRS. |
| verticalUnit | Unit | Μονάδα που θα χρησιμοποιηθεί στο SRS. Εάν `null`, θα χρησιμοποιηθεί το [`Meter`](../../unit/meter/). |
| verticalAxis | Άξονας | Άξονας με "up" ή "down" κατεύθυνση, που θα χρησιμοποιηθεί στο SRS. Εάν `null`, θα χρησιμοποιηθεί άξονας με κατεύθυνση up. |
| αναγνωριστικό | Αναγνωριστικό | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS. Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

### Τιμή επιστροφής

Νέο Κάθετο SRS.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Η κατεύθυνση του *verticalAxis* δεν είναι up ή down. |
| ArgumentNullException | Κάποια από τις απαιτούμενες παραμέτρους είναι null. |

### Δείτε επίσης

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


