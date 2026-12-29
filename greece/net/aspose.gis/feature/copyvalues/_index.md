---
title: "Feature.CopyValues"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Feature method. Αντιγράφει τις τιμές των χαρακτηριστικών από ένα άλλο χαρακτηριστικό"
type: docs
weight: 20
url: /el/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Αντιγράφει τις τιμές των χαρακτηριστικών από ένα άλλο χαρακτηριστικό.

```csharp
public void CopyValues(Feature inputFeature)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| inputFeature | Feature | Το χαρακτηριστικό από το οποίο θα αντιγραφούν οι τιμές. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει σε αυτό το επίπεδο. |
| InvalidOperationException | Το χαρακτηριστικό δεν είναι κλειδωμένο. |
| InvalidOperationException | Η τιμή εισόδου είναι null και το χαρακτηριστικό σε αυτό το χαρακτηριστικό δεν μπορεί να είναι null. |
| [GisException](../../gisexception/) | Ένα χαρακτηριστικό έχει το ίδιο όνομα αλλά διαφορετικούς τύπους δεδομένων στα χαρακτηριστικά. |

## Σχόλια

Αυτή η μέθοδος αντιγράφει μόνο χαρακτηριστικά με τα ίδια ονόματα.

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


