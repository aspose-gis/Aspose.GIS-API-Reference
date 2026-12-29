---
title: "IMultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος IMultiSurface. Λαμβάνει μια προσεγγιστική ή ισοδύναμη μη κυρτή έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη ανοχή"
type: docs
weight: 20
url: /el/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Τιμή επιστροφής

Ένα [`IMultiPolygon`](../../imultipolygon/) που προσεγγίζει ή είναι ισοδύναμο με αυτό το [`IMultiSurface`](../). Αυτό είναι το ισοδύναμο του `ToLinearGeometry` με προεπιλεγμένη `tolerance`. Η τιμή της προεπιλεγμένης `tolerance` εξαρτάται από το [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) αυτής της γεωμετρίας:  Για προβλεπόμενο SRS η ανοχή είναι 0.001 μέτρα (σε μονάδες SRS)  Για γεωγραφικό SRS η ανοχή είναι `1e-5` μοίρες (σε μονάδες SRS)  Για άγνωστο SRS η ανοχή είναι `1e-5` Για περισσότερες λεπτομέρειες σχετικά με τις εφαρμοζόμενες μετασχηματισμούς ανατρέξτε στην προδιαγραφή `ToLinearGeometry` specification.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ανοχή | Double | Η `ανοχή` προς χρήση. Το αποτέλεσμα εγγυάται ότι είναι μικρότερο από `ανοχή` από την καμπυλωτή γεωμετρία, εκτός εάν ο αριθμός των σημείων που απαιτούνται για την εξευθέτηση της γεωμετρίας υπερβαίνει το μέγιστο ανά τεταρτημόριο, που αυτή τη στιγμή είναι ίσο με 10.000 σημεία. |

### Τιμή επιστροφής

Ένα [`IMultiPolygon`](../../imultipolygon/) που προσεγγίζει ή είναι ισοδύναμο με αυτό το [`IMultiSurface`](../):  Εάν αυτό το αντικείμενο είναι το ίδιο το [`IMultiPolygon`](../../imultipolygon/) το αποτέλεσμα είναι ισοδύναμο με αυτό το αντικείμενο Εάν αυτό το αντικείμενο δεν είναι [`IMultiPolygon`](../../imultipolygon/) - όλες οι επιφάνειες γραμμικοποιούνται και δημιουργείται νέο `IMultiPolygon`

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | `ανοχή` είναι μικρότερη ή ίση με `0`. |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


