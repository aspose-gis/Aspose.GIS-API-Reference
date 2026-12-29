---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "SpatialReferenceSystem μέθοδος. Δημιουργήστε προβλεπόμενο SRS από προσαρμοσμένες παραμέτρους"
type: docs
weight: 380
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Δημιουργήστε προβλεπόμενο SRS από προσαρμοσμένες παραμέτρους.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| παράμετροι | ProjectedSpatialReferenceSystemParameters | Παράμετροι για δημιουργία |
| αναγνωριστικό | Αναγνωριστικό | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS. Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

### Τιμή επιστροφής

Νέο προβλεπόμενο SRS.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Η βασική SRS στις παραμέτρους είναι `null`. Η μέθοδος προβολής στις παραμέτρους είναι `null`. |

### Δείτε επίσης

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


