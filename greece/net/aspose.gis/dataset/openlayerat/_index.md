---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Dataset. Ανοίγει το στρώμα στον καθορισμένο δείκτη για ανάγνωση"
type: docs
weight: 140
url: /el/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Ανοίγει το στρώμα στον καθορισμένο δείκτη για ανάγνωση.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| δείκτης | Int32 | Δείκτης του στρώματος προς άνοιγμα. |
| επιλογές | DriverOptions | Επιλογές ανοίγματος. |

### Τιμή επιστροφής

Το στρώμα ανοίχτηκε για ανάγνωση.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτό το σύνολο δεδομένων. |
| ArgumentOutOfRangeException | Ο δείκτης είναι εκτός εύρους |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτό το σύνολο δεδομένων. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το στρώμα. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


