---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος VectorLayer. Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα βάσει τιμών χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως WhereIntersects και NearestTo. Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε forceRebuild για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου."
type: docs
weight: 210
url: /el/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα βάσει τιμών χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως [`WhereIntersects`](../../featuressequence/whereintersects/) και [`NearestTo`](../nearestto/). Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| indexPath | String | Διαδρομή προς το αρχείο δείκτη. |
| forceRebuild | Boolean | Καθορίζει αν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| InvalidOperationException | Το χωρικό ευρετήριο είναι ήδη φορτωμένο για αυτό το επίπεδο. |
| [GisException](../../gisexception/) | Το αρχείο υπάρχει και δεν είναι αρχείο χωρικού ευρετηρίου που δημιουργήθηκε από το Aspose.GIS. |

### Δείτε επίσης

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Φορτώνει το χωρικό ευρετήριο για να επιταχύνει το φιλτράρισμα βάσει τιμών χαρακτηριστικών σε μεθόδους φιλτραρίσματος όπως [`WhereIntersects`](../../featuressequence/whereintersects/) και [`NearestTo`](../nearestto/). Εάν το ευρετήριο δεν υπάρχει, το δημιουργεί πρώτα. Χρησιμοποιήστε *forceRebuild* για να εξαναγκάσετε την επαναδημιουργία του ευρετηρίου.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| indexPath | AbstractPath | Διαδρομή προς το αρχείο δείκτη. |
| forceRebuild | Boolean | Καθορίζει αν θα δημιουργηθεί ξανά ο δείκτης ακόμη και αν υπάρχει ήδη. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η διαδρομή είναι `null`. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| InvalidOperationException | Το χωρικό ευρετήριο είναι ήδη φορτωμένο για αυτό το επίπεδο. |
| [GisException](../../gisexception/) | Το αρχείο υπάρχει και δεν είναι αρχείο χωρικού ευρετηρίου που δημιουργήθηκε από το Aspose.GIS. |

### Δείτε επίσης

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


