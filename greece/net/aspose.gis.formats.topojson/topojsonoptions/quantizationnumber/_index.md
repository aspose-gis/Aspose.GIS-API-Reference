---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα **TopoJsonOptions**. Καθορίζει τον αριθμό κβαντισμού που θα χρησιμοποιηθεί για την κβάντιση των συντεταγμένων και την κωδικοποίηση delta των τόξων στο παραγόμενο **TopoJSON**."
type: docs
weight: 50
url: /el/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Καθορίζει τον αριθμό κβαντισμού που θα χρησιμοποιηθεί για την κβάντιση των συντεταγμένων και την κωδικοποίηση διαφοράς των τόξων στο εξαγόμενο TopoJSON.

```csharp
public int? QuantizationNumber { get; set; }
```

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Το όρισμα είναι μικρότερο από δύο. |

## Σχόλια

Αυτή είναι επιλογή εγγραφής - δεν επηρεάζει την ανάγνωση. Αυτή η επιλογή είναι αμοιβαία αποκλειστική με [`Transform`](../transform/) - μόνο μία από αυτές τις δύο επιλογές μπορεί να είναι μη `null`. Εάν αυτή δεν είναι `null` - οι συντεταγμένες του παραγόμενου **TopoJSON** κβαντίζονται και τα τόξα κωδικοποιούνται σε delta με τον καθορισμένο αριθμό κβαντισμού. Ο αριθμός κβαντισμού καθορίζει τον μέγιστο αριθμό εκφράσιμων τιμών ανά διάσταση στις προκύπτουσες κβαντισμένες συντεταγμένες· συνήθως επιλέγεται μια δύναμη του δέκα. Η προεπιλογή είναι `null`.

### Δείτε επίσης

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


