---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα FileGdbOptions. Απόσταση σύλληψης X και Y"
type: docs
weight: 100
url: /el/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

Ανοχή προσκόλλησης X και Y.

```csharp
public double? XYTolerance { get; set; }
```

## Σχόλια

Αυτή είναι μια επιλογή δημιουργίας και δεν επηρεάζει την ανάγνωση και την επεξεργασία. Αυτή η παράμετρος ελέγχει μια απόσταση σύλληψης που χρησιμοποιείται για προχωρημένες λειτουργίες ArcGIS. Δεν επηρεάζει τη συμπεριφορά του Aspose.GIS, αλλά μπορεί να χρησιμοποιηθεί από το ArcGIS. Η μονάδα της παραμέτρου είναι η μονάδα του συστήματος αναφοράς χώρου. Εάν οριστεί σε `null`, χρησιμοποιείται η προεπιλογή. Η προεπιλογή εξαρτάται από το σύστημα αναφοράς χώρου και ισούται με 0.000000008983153 μοίρες για γεωγραφικά συστήματα ή 0.001 μέτρα για προβλεπόμενα συστήματα (οι τιμές μετατρέπονται στις μονάδες του συστήματος αναφοράς χώρου). Εάν το σύστημα αναφοράς χώρου είναι άγνωστο, η προεπιλογή είναι 0.001.

### Δείτε επίσης

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


