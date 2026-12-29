---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Feature. Λαμβάνει τις τιμές μιας ακολουθίας χαρακτηριστικών ως λίστα."
type: docs
weight: 70
url: /el/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Λαμβάνει τις τιμές μιας ακολουθίας χαρακτηριστικών ως λίστα.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| T | Επιθυμητός τύπος για τις τιμές. |
| attributeName | Όνομα του χαρακτηριστικού. |
| separator | Μια συμβολοσειρά που χρησιμοποιείται για το διαχωρισμό του ονόματος χαρακτηριστικού και της τιμής δείκτη της ακολουθίας. |
| count | Αριθμός τιμών που θα επιστραφούν (τιμές που λείπουν γεμίζονται με null). |

### Τιμή επιστροφής

Λίστα τιμών των χαρακτηριστικών των οποίων τα ονόματα διαφέρουν ανά τιμή δείκτη της ακολουθίας.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όνομα του χαρακτηριστικού είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει σε αυτό το επίπεδο. |
| InvalidOperationException | Το χαρακτηριστικό δεν είναι κλειδωμένο. |
| InvalidOperationException | Η τιμή αυτού του χαρακτηριστικού δεν έχει οριστεί για αυτό το feature. |
| InvalidCastException | Ο ζητούμενος τύπος δεν υλοποιεί το IConvertible. |
| InvalidCastException | Η τιμή του χαρακτηριστικού είναι `null`, αλλά ο ζητούμενος τύπος είναι τύπος τιμής. |
| FormatException | Η μετατροπή απέτυχε επειδή η τιμή έχει εσφαλμένη μορφή. |
| OverflowException | Η μετατροπή απέτυχε λόγω υπερχείλισης. |

## Σχόλια

Αυτό χρησιμοποιεί το [`GetValue`](../getvalue/) για να λάβει μία τιμή. Έτσι, αυτή η μέθοδος μετατρέπει αυτόματα την τιμή στον τύπο που ζητείται στην γενική παράμετρο τύπου. Εάν το χαρακτηριστικό με δείκτη 0 δεν βρεθεί, θα δημιουργήσει ArgumentException.

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


