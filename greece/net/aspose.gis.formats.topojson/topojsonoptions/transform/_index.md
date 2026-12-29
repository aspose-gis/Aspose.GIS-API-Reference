---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Ιδιότητα **TopoJsonOptions**. Καθορίζει το αντικείμενο μετασχηματισμού που θα χρησιμοποιηθεί για την κβάντιση των συντεταγμένων και την κωδικοποίηση delta των τόξων στο παραγόμενο **TopoJSON**."
type: docs
weight: 60
url: /el/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Καθορίζει το αντικείμενο μετασχηματισμού που θα χρησιμοποιηθεί για την κβάντιση των συντεταγμένων και την κωδικοποίηση διαφοράς των τόξων στο εξαγόμενο TopoJSON.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Σχόλια

Αυτή είναι επιλογή εγγραφής - δεν επηρεάζει την ανάγνωση. Αυτή η επιλογή είναι αμοιβαία αποκλειστική με [`QuantizationNumber`](../quantizationnumber/) - μόνο μία από αυτές τις δύο επιλογές μπορεί να είναι μη `null`. Εάν αυτή δεν είναι `null` - οι συντεταγμένες του παραγόμενου **TopoJSON** κβαντίζονται και τα τόξα κωδικοποιούνται σε delta με το καθορισμένο αντικείμενο μετασχηματισμού. Αναφερθείτε στην προδιαγραφή **TopoJSON** για περισσότερες λεπτομέρειες σχετικά με το αντικείμενο μετασχηματισμού. Η προεπιλογή είναι `null`.

### Δείτε επίσης

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


