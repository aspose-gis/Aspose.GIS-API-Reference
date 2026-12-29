---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Φορτώνει το ευρετήριο χαρακτηριστικών για να επιταχύνει το φιλτράρισμα με βάση την τιμή των χαρακτηριστικών σε μεθόδους φίλτρου όπως WhereGreater. Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε forceRebuild για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου."
type: docs
weight: 200
url: /el/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Φορτώνει δείκτη χαρακτηριστικού για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως [`WhereGreater`](../../featuressequence/wheregreater/). Εάν ο δείκτης δεν υπάρχει, τον δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του δείκτη.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| indexPath | String | Διαδρομή προς το αρχείο δείκτη. |
| attributeName | String | Όνομα του χαρακτηριστικού για το οποίο θα δημιουργηθεί ο δείκτης. |
| forceRebuild | Boolean | Καθορίζει αν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει στο στρώμα. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| InvalidOperationException | Ο δείκτης για το καθορισμένο χαρακτηριστικό έχει ήδη φορτωθεί για αυτό το στρώμα. |
| [GisException](../../gisexception/) | Το αρχείο υπάρχει και δεν είναι αρχείο δείκτη χαρακτηριστικού που δημιουργήθηκε από το Aspose.GIS. |

### Δείτε επίσης

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Φορτώνει δείκτη χαρακτηριστικού για να επιταχύνει το φιλτράρισμα κατά τιμή χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως [`WhereGreater`](../../featuressequence/wheregreater/). Εάν ο δείκτης δεν υπάρχει, τον δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του δείκτη.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| indexPath | AbstractPath | Διαδρομή προς το αρχείο δείκτη. |
| attributeName | String | Όνομα του χαρακτηριστικού για το οποίο θα δημιουργηθεί ο δείκτης. |
| forceRebuild | Boolean | Καθορίζει αν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |
| ArgumentException | Το χαρακτηριστικό με αυτό το όνομα δεν υπάρχει στο στρώμα. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| InvalidOperationException | Ο δείκτης για το καθορισμένο χαρακτηριστικό έχει ήδη φορτωθεί για αυτό το στρώμα. |
| [GisException](../../gisexception/) | Το αρχείο υπάρχει και δεν είναι αρχείο δείκτη χαρακτηριστικού που δημιουργήθηκε από το Aspose.GIS. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


