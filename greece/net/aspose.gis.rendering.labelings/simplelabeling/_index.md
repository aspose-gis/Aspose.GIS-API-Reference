---
title: "Κλάση SimpleLabeling"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling class. Μια απλή σήμανση τοποθετεί ετικέτα σε κάθε χαρακτηριστικό"
type: docs
weight: 4150
url: /el/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

Μια απλή ετικετοποίηση τοποθετεί ετικέτα σε κάθε χαρακτηριστικό.

```csharp
public class SimpleLabeling : Labeling
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | Αρχικοποιεί μια νέα παρουσία της κλάσης `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | Αρχικοποιεί μια νέα παρουσία της κλάσης `SimpleLabeling`. |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | Αρχικοποιεί μια νέα παρουσία της κλάσης `SimpleLabeling`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | Μια κλήση επιστροφής που χρησιμοποιείται για τη διαμόρφωση αυτής της σήμανσης πριν από την επεξεργασία ενός χαρακτηριστικού. |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | Καθορίζει το χρώμα του κειμένου. |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | Οικογένεια γραμματοσειράς για την απόδοση του κειμένου. Η προεπιλογή είναι τιμή εξαρτημένη από το σύστημα. |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | Μέγεθος του κειμένου. |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | Στυλ που εφαρμόζεται στο κείμενο. |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | Παρέχει έναν τρόπο να αντικαταστήσει τη γεωμετρία του χαρακτηριστικού με μια τροποποιημένη για σήμανση. Αυτή η κλήση επιστροφής καλείται πρώτη μετά το [`FeatureBasedConfiguration`](./featurebasedconfiguration/). Η προεπιλογή είναι `null` (χρησιμοποιήστε τη γεωμετρία του χαρακτηριστικού όπως είναι). |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | Χρώμα του περιγράμματος (stroke) γύρω από το κείμενο. |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | Μέγεθος του περιγράμματος (stroke) γύρω από το κείμενο. |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | Όνομα ιδιότητας που θα χρησιμοποιηθεί ως πηγή ετικετών. Αγνοείται εάν έχει οριστεί το [`LabelExpression`](./labelexpression/). Πρέπει είτε το [`LabelAttribute`](./labelattribute/) είτε το [`LabelExpression`](./labelexpression/) να οριστεί πριν από την απόδοση· διαφορετικά ρίχνεται InvalidOperationException. |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | Παρέχει έναν τρόπο να προσαρμόσετε και να μορφοποιήσετε το κείμενο της ετικέτας. Εάν οριστεί, παρακάμπτει το [`LabelAttribute`](./labelattribute/). Πρέπει είτε το [`LabelAttribute`](./labelattribute/) είτε το [`LabelExpression`](./labelexpression/) να οριστεί πριν από την απόδοση· διαφορετικά ρίχνεται InvalidOperationException. |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | Καθορίζει τη συμπεριφορά απόδοσης για γεωμετρίες πολλαπλών τμημάτων. Η προεπιλογή είναι All. |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | Η τοποθέτηση ετικετών καθορίζει πώς τοποθετούνται οι ετικέτες σε σχέση με τις γεωμετρίες του χαρακτηριστικού. |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | Δείχνει την προτεραιότητα αυτής της ετικέτας σε περίπτωση που επικαλύπτεται με άλλη ετικέτα. Η ετικέτα με χαμηλότερη προτεραιότητα δεν αποδίδεται. Η προεπιλογή είναι 1000. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | Κλωνοποιεί αυτό το αντικείμενο. |

### Δείτε επίσης

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


