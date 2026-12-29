---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος NumericFormat. Μετατρέπει έναν αριθμό σε κείμενο σταθερού σημείου χωρίς επιστημονική σημειογραφία"
type: docs
weight: 20
url: /el/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Μετατρέπει έναν αριθμό σε κείμενο σταθερής υποδιαστολής χωρίς επιστημονική σημειογραφία.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| significantDigits | Int32 | Αριθμός σημαντικών ψηφίων. Η μέγιστη διαθέσιμη ακρίβεια είναι "308" |

### Τιμή επιστροφής

Ο προσδιοριστής στρογγυλοποίησης ακρίβειας.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο αριθμός των σημαντικών ψηφίων είναι μικρότερος από 0 ή μεγαλύτερος από 308. |

## Σχόλια

Εσωτερικά ο κώδικας δημιουργεί συμβολοσειρές αριθμών για WKT μέσω: coordinate.ToString(\"0.##..\", CultureInfo.InvariantCulture) απόφαση.

### Δείτε επίσης

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


