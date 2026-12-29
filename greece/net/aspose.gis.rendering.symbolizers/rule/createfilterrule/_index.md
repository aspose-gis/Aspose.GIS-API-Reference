---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Rule. Δημιουργεί νέο κανόνα που εφαρμόζει έναν συμβολιστή στο χαρακτηριστικό όποτε περνά το φίλτρο"
type: docs
weight: 20
url: /el/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Δημιουργεί νέο κανόνα που εφαρμόζει έναν συμβολιστή στο χαρακτηριστικό όποτε περνά το φίλτρο.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filter | Func`2 | Καθορίζει πότε πρέπει να χρησιμοποιηθεί ο συμβολιστής. |
| symbolizer | VectorSymbolizer | Συμβολιστής για εφαρμογή. |

### Τιμή επιστροφής

Το νέο αντικείμενο Rule.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το φίλτρο είναι `null`. |

### Δείτε επίσης

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


