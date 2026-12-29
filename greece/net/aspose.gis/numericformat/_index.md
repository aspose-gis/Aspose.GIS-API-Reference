---
title: "Κλάση NumericFormat"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.NumericFormat κλάση. Το NumericFormat χρησιμοποιείται για τη μορφοποίηση κοινών αριθμητικών τύπων σε κείμενο"
type: docs
weight: 3440
url: /el/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` χρησιμοποιείται για τη μορφοποίηση κοινών αριθμητικών τύπων σε κείμενο.

```csharp
public abstract class NumericFormat
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Μετατρέπει και προσπαθεί να διασφαλίσει ότι μια αριθμητική τιμή που μετατρέπεται σε συμβολοσειρά αναλύεται ξανά στην ίδια αριθμητική τιμή. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Μετατρέπει έναν αριθμό σε κείμενο σταθερής υποδιαστολής χωρίς επιστημονική σημειογραφία. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Μετατρέπει έναν αριθμό στην πιο συμπαγή μορφή, είτε σταθερής υποδιαστολής είτε επιστημονική σημειογραφία, ανάλογα με τον τύπο του αριθμού και αν υπάρχει προδιαγραφέας ακρίβειας. Συνιστάται η χρήση. |

## Σχόλια

Υπάρχουν τρεις τύποι του `NumericFormat`: General - σταθερής υποδιαστολής ή επιστημονική σημειογραφία. Ορισμένος αριθμός ψηφίων είναι σημαντικός. RoundTrip - σταθερής υποδιαστολής ή επιστημονική σημειογραφία. Μέγιστος αριθμός ψηφίων είναι σημαντικός. Flat - μορφή σταθερής υποδιαστολής. Ορισμένος αριθμός ψηφίων είναι σημαντικός.  Ένα `NumericFormat` μπορεί να οριστεί στο [`IGeometry`](../../aspose.gis.geometries/igeometry/) μέσω του [`AsText`](../../aspose.gis.geometries/igeometry/astext/) προκειμένου να καθορίσει τη μορφή αριθμού όταν μεταφράζεται η γεωμετρία στο Well-Known Text (WKT) αναπαράσταση.

### Δείτε επίσης

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


