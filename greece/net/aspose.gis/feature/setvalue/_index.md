---
title: "Feature.SetValue"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Feature. Ορίζει μια νέα τιμή για ένα χαρακτηριστικό."
type: docs
weight: 100
url: /el/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Ορίζει μια νέα τιμή για ένα χαρακτηριστικό.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| T | Ο τύπος της τιμής. |
| attributeName | Το όνομα του χαρακτηριστικού. |
| τιμή | Η τιμή του χαρακτηριστικού. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όνομα του χαρακτηριστικού είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει σε αυτό το επίπεδο. |
| InvalidOperationException | Το χαρακτηριστικό δεν είναι κλειδωμένο. |
| InvalidCastException | Ο τύπος της τιμής δεν υλοποιεί το IConvertible. |
| FormatException | Η μετατροπή απέτυχε επειδή η τιμή έχει εσφαλμένη μορφή. |
| OverflowException | Η μετατροπή απέτυχε λόγω υπερχείλισης. |

## Σχόλια

Αυτή η μέθοδος μετατρέπει αυτόματα την τιμή στον τύπο του χαρακτηριστικού.

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


