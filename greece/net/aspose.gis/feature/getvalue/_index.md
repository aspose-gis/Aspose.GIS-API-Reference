---
title: "Feature.GetValue"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Feature method. Λαμβάνει την τιμή ενός χαρακτηριστικού"
type: docs
weight: 30
url: /el/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Λαμβάνει την τιμή ενός χαρακτηριστικού.

```csharp
public object GetValue(string attributeName)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| attributeName | String | Όνομα του χαρακτηριστικού. |

### Τιμή επιστροφής

Τιμή του χαρακτηριστικού.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όνομα του χαρακτηριστικού είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει σε αυτό το επίπεδο. |
| InvalidOperationException | Το χαρακτηριστικό δεν είναι κλειδωμένο. |
| InvalidOperationException | Η τιμή αυτού του χαρακτηριστικού δεν έχει οριστεί για αυτό το feature. |

## Σχόλια

Εάν η στρώση δεν απαιτεί τα χαρακτηριστικά της να έχουν τιμές για όλα τα χαρακτηριστικά που ορίζονται για τη στρώση, αυτή η μέθοδος μπορεί να αποτύχει με InvalidOperationException όταν ζητείται μια ελλιπής τιμή. Όταν εργάζεστε με τέτοιες στρώσεις, σκεφτείτε να χρησιμοποιήσετε [`GetValueOrDefault`](../getvalueordefault/).

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Λαμβάνει την τιμή ενός χαρακτηριστικού.

```csharp
public T GetValue<T>(string attributeName)
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| T | Επιθυμητός τύπος για την τιμή. |
| attributeName | Όνομα του χαρακτηριστικού. |

### Τιμή επιστροφής

Τιμή του χαρακτηριστικού.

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

Αυτή η μέθοδος μετατρέπει αυτόματα την τιμή στον τύπο που ζητείται στην γενική παράμετρο τύπου.  Εάν η στρώση δεν απαιτεί τα χαρακτηριστικά της να έχουν τιμές για όλα τα χαρακτηριστικά που ορίζονται για τη στρώση, αυτή η μέθοδος μπορεί να αποτύχει με InvalidOperationException όταν ζητείται μια ελλιπής τιμή. Όταν εργάζεστε με τέτοιες στρώσεις, σκεφτείτε να χρησιμοποιήσετε [`GetValueOrDefault`](../getvalueordefault/).

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


