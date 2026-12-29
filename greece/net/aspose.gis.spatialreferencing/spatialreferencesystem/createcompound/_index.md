---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "SpatialReferenceSystem μέθοδος. Δημιουργήστε σύνθετο SRS"
type: docs
weight: 340
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Δημιουργήστε σύνθετο SRS.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του νέου SRS. |
| κεφαλή | SpatialReferenceSystem | Κεφαλή SRS του νέου SRS. |
| ουρά | SpatialReferenceSystem | Ουρά SRS του νέου SRS. |
| αναγνωριστικό | Αναγνωριστικό | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS. Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

### Τιμή επιστροφής

Νέο Σύνθετο SRS.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Οποιοδήποτε όρισμα εκτός του *identifier* είναι `null`. |
| InvalidOperationException | *head* ή *tail* είναι σύνθετα SRS από μόνα τους. |

### Δείτε επίσης

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


