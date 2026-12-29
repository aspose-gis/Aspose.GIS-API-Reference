---
title: "Κλάση PrecisionModel"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.PrecisionModel κλάση. Το PrecisionModel καθορίζει έναν αριθμό σημαντικών ψηφίων σε μια συντεταγμένη."
type: docs
weight: 3700
url: /el/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` καθορίζει έναν αριθμό σημαντικών ψηφίων σε μια συντεταγμένη.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Επιστρέφει ένα ακριβές μοντέλο ακρίβειας. Σύμφωνα με το ακριβές μοντέλο ακρίβειας, όλα τα ψηφία σε μια τιμή double είναι σημαντικά. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει αν αυτό το μοντέλο ακρίβειας είναι ακριβές. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Λαμβάνει μια τιμή που υποδεικνύει αν αυτό το μοντέλο ακρίβειας είναι στρογγυλοποιημένο. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Λαμβάνει τον αριθμό των σημαντικών ψηφίων σε ένα μοντέλο ακρίβειας εάν είναι στρογγυλοποιημένο. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Επιστρέφει ένα μοντέλο ακρίβειας στρογγυλοποίησης. Σύμφωνα με το μοντέλο ακρίβειας στρογγυλοποίησης, μόνο ένας περιορισμένος αριθμός ψηφίων είναι σημαντικός. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Δείχνει εάν το τρέχον αντικείμενο είναι ίσο με άλλο αντικείμενο του ίδιου τύπου. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Δείχνει εάν το τρέχον αντικείμενο είναι ίσο με άλλο αντικείμενο του ίδιου τύπου. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Λειτουργεί ως η προεπιλεγμένη συνάρτηση κατακερματισμού. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Υλοποιεί τον τελεστή ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Υλοποιεί τον τελεστή !=. |

## Σχόλια

Υπάρχουν δύο τύποι του PrecisionModel: Exact `PrecisionModel` (όλα τα ψηφία είναι σημαντικά); Rounded `PrecisionModel` (ορισμένος αριθμός ψηφίων είναι σημαντικός). Ένα `PrecisionModel` μπορεί να οριστεί στο [`VectorLayer`](../vectorlayer/) μέσω του [`DriverOptions`](../driveroptions/) ώστε να στρογγυλοποιεί τις συντεταγμένες κατά τη γραφή ή την ανάγνωση γεωμετριών.

### Δείτε επίσης

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


