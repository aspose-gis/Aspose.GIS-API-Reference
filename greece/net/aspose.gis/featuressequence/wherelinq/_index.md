---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος FeaturesSequence. Συνδυάζει κριτήρια επιλογής σε ένα ενιαίο ερώτημα χρησιμοποιώντας linq"
type: docs
weight: 110
url: /el/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Συνδυάζοντας κριτήρια επιλογής σε ένα ενιαίο ερώτημα χρησιμοποιώντας linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filteringPredicate | Func`2 | Λειτουργία Lambda για φιλτράρισμα. |

### Τιμή επιστροφής

Στοιχεία με τιμή ιδιότητας που ικανοποιούν τις συνθήκες επιλογής.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NullReferenceException | Εάν η βασική σειρά είναι null ή το πρόβλεμμα είναι null. |

### Δείτε επίσης

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


