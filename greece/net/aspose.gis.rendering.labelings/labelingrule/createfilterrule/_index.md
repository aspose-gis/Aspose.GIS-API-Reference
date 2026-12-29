---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος LabelingRule. Δημιουργεί νέο κανόνα που εφαρμόζει ετικετοποίηση σε χαρακτηριστικό όποτε περνά το φίλτρο"
type: docs
weight: 20
url: /el/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Δημιουργεί νέο κανόνα που εφαρμόζει ετικετοποίηση στο χαρακτηριστικό όποτε περνά το φίλτρο.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filter | Func`2 | Καθορίζει πότε πρέπει να χρησιμοποιηθεί η ετικετοποίηση. |
| labeling | Labeling | Ετικετοποίηση προς εφαρμογή. |

### Τιμή επιστροφής

Νέο αντικείμενο LabelingRule.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το φίλτρο είναι `null`. |

### Δείτε επίσης

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


