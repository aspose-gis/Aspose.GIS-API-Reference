---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry method. Επιστρέφει μια προσεγγιστική ή ισοδύναμη μη καμπυλωτή έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη ανοχή."
type: docs
weight: 350
url: /el/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`.

```csharp
public IGeometry ToLinearGeometry()
```

### Τιμή επιστροφής

Μια γεωμετρία που δεν έχει καμπυλωτές γεωμετρίες. Αυτό είναι το ισοδύναμο του `ToLinearGeometry` με την προεπιλεγμένη `tolerance`. Η προεπιλεγμένη `tolerance` ορίζεται από το [`SpatialReferenceSystem`](../spatialreferencesystem/) αυτής της γεωμετρίας:  Για προβλεπόμενο SRS η ανοχή είναι 0.001 μέτρα (σε μονάδες SRS)  Για γεωγραφικό SRS η ανοχή είναι `1e-5` μοίρες (σε μονάδες SRS)  Για άγνωστο SRS η ανοχή είναι `1e-5`  Για περισσότερες λεπτομέρειες σχετικά με τις εφαρμοζόμενες μετασχηματισμούς ανατρέξτε στην προδιαγραφή `ToLinearGeometry`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ανοχή | Double | Η `tolerance` προς χρήση. Το αποτέλεσμα εγγυάται ότι είναι μικρότερο από `tolerance` από την καμπυλωτή γεωμετρία, εκτός εάν ο αριθμός των σημείων που απαιτούνται για την εξομάλυνση της γεωμετρίας υπερβαίνει το μέγιστο ανά τεταρτημόριο, το οποίο αυτή τη στιγμή ισούται με 10000 σημεία. |

### Τιμή επιστροφής

Μια γεωμετρία που δεν έχει καμπυλωτές γεωμετρίες. Εφαρμόζονται οι ακόλουθοι μετασχηματισμοί: τα CircularStrings γραμμικοποιούνται (μετατρέπονται σε LineStrings με καθορισμένη *tolerance*) τα CompoundCurves ενώνουνται σε `LineString`s τα CurvePolygons μετατρέπονται σε Polygons τα MultiCurves μετατρέπονται σε MultiLineStrings τα MultiSurfaces μετατρέπονται σε MultiPolygons  Ως αποτέλεσμα, το [`HasCurveGeometry`](../hascurvegeometry/) της εξόδου γεωμετρίας είναι `false`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | `ανοχή` είναι μικρότερη ή ίση με `0`. |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


