---
title: "FileDriver.EditLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FileDriver. Ανοίγει ένα επίπεδο για επεξεργασία"
type: docs
weight: 70
url: /el/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Ανοίγει ένα στρώμα για επεξεργασία.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | String | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Ανοίγει ένα στρώμα για επεξεργασία.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | AbstractPath | Διαδρομή προς το αρχείο. |
| επιλογές | DriverOptions | Επιλογές ειδικές για τον οδηγό. |

### Τιμή επιστροφής

Μία παρουσία του [`VectorLayer`](../../vectorlayer/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentException | Το αντικείμενο Options έχει λανθασμένο τύπο για αυτόν τον οδηγό. |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| [GisException](../../gisexception/) | Σφάλμα κατά την ανάγνωση του χαρακτηριστικού από το αρχείο. |
| NotSupportedException | Ο οδηγός δεν μπορεί να επεξεργαστεί επίπεδα. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |

## Σχόλια

Ο οδηγός δημιουργεί ένα εσωτερικό επίπεδο με όλα τα χαρακτηριστικά. Αλλά έχουμε τη δυνατότητα να χρησιμοποιήσουμε χώρο δίσκου αντί για RAM. Υπάρχουν οδηγοί για πιο βέλτιστη χρήση των πόρων (δείτε την τεκμηρίωση του συγκεκριμένου οδηγού). Επίσης, ο οδηγός μπορεί να επεξεργαστεί ένα επίπεδο εάν μπορεί να δημιουργήσει και να ανοίξει τα επίπεδα.

### Δείτε επίσης

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


