---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "FeatureAttribute ιδιότητα. Λαμβάνει ή ορίζει μια τιμή για το χαρακτηριστικό που υποδεικνύει ελλιπή δεδομένα"
type: docs
weight: 50
url: /el/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Λαμβάνει ή ορίζει μια τιμή για το χαρακτηριστικό, η οποία υποδεικνύει ελλιπή δεδομένα.

```csharp
public object DefaultValue { get; set; }
```

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Το χαρακτηριστικό είναι κλειδωμένο. |
| InvalidOperationException | Το χαρακτηριστικό δεν επιτρέπει τιμές `null`. |

## Σχόλια

Αυτή είναι η τιμή που αντιπροσωπεύει ένα ελλιπές κομμάτι πληροφορίας, όταν ένα χαρακτηριστικό δεν επιτρέπει την τιμή `null`. Για χαρακτηριστικά που επιτρέπουν τιμές `null` ([`CanBeNull`](../canbenull/) == `true`), το `DefaultValue` είναι `null` εκτός εάν αλλάξει ρητά.

### Δείτε επίσης

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


