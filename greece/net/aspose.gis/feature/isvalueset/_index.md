---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Feature method. Ελέγχει εάν η τιμή του χαρακτηριστικού έχει οριστεί σε αυτό το χαρακτηριστικό"
type: docs
weight: 90
url: /el/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Ελέγχει εάν η τιμή του χαρακτηριστικού έχει οριστεί σε αυτό το χαρακτηριστικό.

```csharp
public bool IsValueSet(string attributeName)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| attributeName | String | Όνομα του χαρακτηριστικού. |

### Τιμή επιστροφής

`true` εάν η τιμή για το συγκεκριμένο χαρακτηριστικό έχει οριστεί· διαφορετικά, `false`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Το χαρακτηριστικό δεν είναι κλειδωμένο. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει σε αυτό το επίπεδο. |
| ArgumentNullException | Το όνομα του χαρακτηριστικού είναι `null`. |

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


