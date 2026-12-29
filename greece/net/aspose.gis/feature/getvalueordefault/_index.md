---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Feature. Λαμβάνει την τιμή ενός χαρακτηριστικού ή το DefaultValue εάν η τιμή δεν έχει οριστεί ή είναι null."
type: docs
weight: 40
url: /el/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Λαμβάνει την τιμή ενός χαρακτηριστικού, ή το [`DefaultValue`](../../featureattribute/defaultvalue/) εάν η τιμή δεν έχει οριστεί ή είναι `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Αυτή η μέθοδος μετατρέπει αυτόματα την τιμή στον τύπο που ζητείται στην γενική παράμετρο τύπου.

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Λαμβάνει την τιμή ενός χαρακτηριστικού, ή το [`DefaultValue`](../../featureattribute/defaultvalue/) εάν η τιμή δεν έχει οριστεί ή είναι `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| attributeName | String | Όνομα του χαρακτηριστικού. |
| defaultValue | Object | Η τιμή που θα επιστραφεί εάν λείπει η τιμή του χαρακτηριστικού. Η προεπιλεγμένη τιμή είναι `null`. |

### Τιμή επιστροφής

Τιμή του χαρακτηριστικού.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όνομα του χαρακτηριστικού είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει σε αυτό το επίπεδο. |
| InvalidOperationException | Το χαρακτηριστικό δεν είναι κλειδωμένο. |
| InvalidOperationException | Η τιμή αυτού του χαρακτηριστικού δεν έχει οριστεί για αυτό το feature. |

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Λαμβάνει την τιμή ενός χαρακτηριστικού, ή το [`DefaultValue`](../../featureattribute/defaultvalue/) εάν η τιμή δεν έχει οριστεί ή είναι `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| T | Επιθυμητός τύπος για την τιμή. |
| attributeName | Όνομα του χαρακτηριστικού. |
| defaultValue | Η τιμή που θα επιστραφεί εάν λείπει η τιμή του χαρακτηριστικού. |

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

Αυτή η μέθοδος μετατρέπει αυτόματα την τιμή στον τύπο που ζητείται στην γενική παράμετρο τύπου.

### Δείτε επίσης

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


