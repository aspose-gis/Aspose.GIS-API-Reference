---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "SpatialReferenceSystem μέθοδος. Δημιουργήστε τοπικό Σύστημα Αναφοράς Χώρου"
type: docs
weight: 370
url: /el/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Δημιουργήστε τοπικό Σύστημα Αναφοράς Χώρου.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του Συστήματος Αναφοράς Χώρου. |
| δεδομένο | LocalDatum | Το Datum που θα χρησιμοποιηθεί στο SRS. |
| μονάδα | Μονάδα | Μονάδα που θα χρησιμοποιηθεί στο SRS. |
| άξονες | ICollection`1 | Άξονες που θα χρησιμοποιηθούν στο SRS. Πρέπει να μην είναι κενά |
| αναγνωριστικό | Αναγνωριστικό | Αναγνωριστικό, που θα προσαρτηθεί στο SRS. Η προσθήκη ενός Αναγνωριστικού δεν θα τροποποιήσει άλλες παραμέτρους του SRS. Εξαρτάται από εσάς να διασφαλίσετε τη συνέπεια του αναγνωριστικού και των παραμέτρων του SRS. |

### Τιμή επιστροφής

Νέο Τοπικό Σύστημα Αναφοράς Χώρου.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Πρέπει να υπάρχει τουλάχιστον ένας άξονας. |
| InvalidOperationException | *axises* είναι κενό. |
| ArgumentNullException | Οποιοδήποτε όρισμα, εκτός από *identifier*, είναι null. |

### Δείτε επίσης

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


