---
title: "Surface.ToLinearGeometry"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Surface. Λαμβάνει μια προσεγγιστική ή ισοδύναμη μη καμπυλωτή έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη ανοχή"
type: docs
weight: 40
url: /el/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`.

```csharp
public IPolygon ToLinearGeometry()
```

### Τιμή επιστροφής

Ένα [`IPolygon`](../../ipolygon/) που προσεγγίζει ή είναι ισοδύναμο με αυτό το `ISurface`. Αυτό είναι το ισοδύναμο του [`ToLinearGeometry`](../../isurface/tolineargeometry/) με προεπιλεγμένη `ανοχή`. Η τιμή της προεπιλεγμένης `ανοχής` εξαρτάται από το [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) αυτής της γεωμετρίας:  Για προβλεπόμενο SRS η ανοχή είναι 0,001 μέτρα (σε μονάδες SRS)  Για γεωγραφικό SRS η ανοχή είναι `1e-5` μοίρες (σε μονάδες SRS)  Για άγνωστο SRS η ανοχή είναι `1e-5`  Για περισσότερες λεπτομέρειες σχετικά με τις εφαρμοζόμενες μετασχηματίσεις, ανατρέξτε στην προδιαγραφή του [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ανοχή | Double | Η `ανοχή` προς χρήση. Το αποτέλεσμα εγγυάται ότι είναι μικρότερο από `ανοχή` από την καμπυλωτή γεωμετρία, εκτός εάν ο αριθμός των σημείων που απαιτούνται για την εξευθέτηση της γεωμετρίας υπερβαίνει το μέγιστο ανά τεταρτημόριο, που αυτή τη στιγμή είναι ίσο με 10.000 σημεία. |

### Τιμή επιστροφής

Ένα [`IPolygon`](../../ipolygon/) που προσεγγίζει ή είναι ισοδύναμο με αυτό το `ISurface`:  Εάν αυτό το αντικείμενο είναι το ίδιο το [`IPolygon`](../../ipolygon/) το αποτέλεσμα είναι ισοδύναμο με αυτό το αντικείμενο Εάν αυτό το αντικείμενο δεν είναι [`IPolygon`](../../ipolygon/) εξευθετείται και δημιουργείται το [`IPolygon`](../../ipolygon/)

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | `ανοχή` είναι μικρότερη ή ίση με `0`. |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


