---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Dataset. Ανοίγει το επίπεδο με το καθορισμένο όνομα για επεξεργασία"
type: docs
weight: 100
url: /el/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Ανοίγει το στρώμα με το καθορισμένο όνομα για επεξεργασία.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| δείκτης | Int32 | Δείκτης του επιπέδου για επεξεργασία. |
| επιλογές | DriverOptions | Επιλογές ανοίγματος. |
| spatialReferenceSystem | SpatialReferenceSystem | Σύστημα χωρικής αναφοράς για νέα γεωμετρία. |

### Τιμή επιστροφής

Το επίπεδο ανοίχτηκε για επεξεργασία.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το επίπεδο με το καθορισμένο όνομα δεν υπάρχει· το αντικείμενο Options έχει λανθασμένο τύπο για αυτό το σύνολο δεδομένων. |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτό το σύνολο δεδομένων. |
| ArgumentNullException | Το όνομα είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το στρώμα. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


