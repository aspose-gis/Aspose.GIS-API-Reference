---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Dataset. Ανοίγει το στρώμα με το καθορισμένο όνομα για ανάγνωση"
type: docs
weight: 130
url: /el/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Ανοίγει το στρώμα με το καθορισμένο όνομα για ανάγνωση.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| όνομα | String | Όνομα του στρώματος προς άνοιγμα. |
| επιλογές | DriverOptions | Επιλογές ανοίγματος. |

### Τιμή επιστροφής

Το στρώμα ανοίχτηκε για ανάγνωση.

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


