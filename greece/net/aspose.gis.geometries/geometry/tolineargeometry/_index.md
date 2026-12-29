---
title: "Geometry.ToLinearGeometry"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Λαμβάνει προσεγγιστική ή ισοδύναμη μη‑καμπυλωτή έκδοση αυτού του γεωμετρικού αντικειμένου χρησιμοποιώντας την προεπιλεγμένη ανοχή"
type: docs
weight: 400
url: /el/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`.

```csharp
public IGeometry ToLinearGeometry()
```

### Τιμή επιστροφής

Ένα γεωμετρικό αντικείμενο που δεν περιέχει καμπυλωτές γεωμετρίες. Αυτό είναι το ισοδύναμο του [`ToLinearGeometry`](../../igeometry/tolineargeometry/) με προεπιλεγμένη `tolerance`. Η προεπιλεγμένη `tolerance` ορίζεται από το [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) αυτού του γεωμετρικού αντικειμένου:  Για προβλεπόμενο SRS η ανοχή είναι 0.001 μέτρα (σε μονάδες SRS)  Για γεωγραφικό SRS η ανοχή είναι `1e-5` μοίρες (σε μονάδες SRS)  Για άγνωστο SRS η ανοχή είναι `1e-5` Για περισσότερες λεπτομέρειες σχετικά με τις εφαρμοζόμενες μετασχηματισμούς ανατρέξτε στην προδιαγραφή του [`ToLinearGeometry`](../../igeometry/tolineargeometry/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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

Ένα γεωμετρικό αντικείμενο που δεν περιέχει καμπυλωτές γεωμετρίες. Εφαρμόζονται οι ακόλουθες μετασχηματισμοί: Τα CircularStrings εξομαλύνονται (μετατρέπονται σε LineStrings με καθορισμένη *tolerance*) Τα CompoundCurves ενώνουνται σε `LineString`s Τα CurvePolygons μετατρέπονται σε Polygons Τα MultiCurves μετατρέπονται σε MultiLineStrings Τα MultiSurfaces μετατρέπονται σε MultiPolygons  Ως αποτέλεσμα, το [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) της εξόδου γεωμετρίας είναι `false`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | `ανοχή` είναι μικρότερη ή ίση με `0`. |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


