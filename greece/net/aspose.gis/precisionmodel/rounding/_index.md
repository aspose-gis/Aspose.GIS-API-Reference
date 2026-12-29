---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "PrecisionModel μέθοδος. Επιστρέφει ένα μοντέλο στρογγυλοποίησης ακρίβειας. Σύμφωνα με το μοντέλο στρογγυλοποίησης, μόνο περιορισμένος αριθμός ψηφίων είναι σημαντικός"
type: docs
weight: 20
url: /el/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Επιστρέφει ένα μοντέλο ακρίβειας στρογγυλοποίησης. Σύμφωνα με το μοντέλο ακρίβειας στρογγυλοποίησης, μόνο ένας περιορισμένος αριθμός ψηφίων είναι σημαντικός.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| significantDigits | Int32 | Αριθμός σημαντικών ψηφίων. |

### Τιμή επιστροφής

Μοντέλο στρογγυλοποίησης ακρίβειας.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | Ο αριθμός των σημαντικών ψηφίων είναι μικρότερος από 0 ή μεγαλύτερος από 15. |

## Σχόλια

Όταν εφαρμόζεται σε μια συντεταγμένη, ο παρακάτω κώδικας χρησιμοποιείται για τη μείωση της ακρίβειας:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Δείτε επίσης

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


