---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Curve μέθοδος. Λαμβάνει μια προσεγγιστική ή ισοδύναμη μη-καμπυλική έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη ανοχή"
type: docs
weight: 70
url: /el/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`.

```csharp
public ILineString ToLinearGeometry()
```

### Τιμή επιστροφής

Ένα [`ILineString`](../../ilinestring/) που προσεγγίζει ή είναι ισοδύναμο με αυτήν την καμπύλη. Αυτό είναι το ισοδύναμο του [`ToLinearGeometry`](../../icurve/tolineargeometry/) με προεπιλεγμένο `tolerance`. Η τιμή του προεπιλεγμένου `tolerance` εξαρτάται από το [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) αυτής της γεωμετρίας:  Για προβλεπόμενο SRS η ανοχή είναι 0.001 μέτρα (σε μονάδες SRS)  Για γεωγραφικό SRS η ανοχή είναι `1e-5` μοίρες (σε μονάδες SRS)  Για άγνωστο SRS η ανοχή είναι `1e-5` Για περισσότερες λεπτομέρειες σχετικά με τις εφαρμοζόμενες μετασχηματισμούς ανατρέξτε στην προδιαγραφή του [`ToLinearGeometry`](../../icurve/tolineargeometry/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ανοχή | Double | Η `ανοχή` προς χρήση. Το αποτέλεσμα εγγυάται ότι είναι μικρότερο από `ανοχή` από την καμπυλωτή γεωμετρία, εκτός εάν ο αριθμός των σημείων που απαιτούνται για την εξευθέτηση της γεωμετρίας υπερβαίνει το μέγιστο ανά τεταρτημόριο, που αυτή τη στιγμή είναι ίσο με 10.000 σημεία. |

### Τιμή επιστροφής

Ένα [`ILineString`](../../ilinestring/) που προσεγγίζει ή είναι ισοδύναμο με αυτήν την καμπύλη:  Εάν αυτό το αντικείμενο είναι το ίδιο το [`ILineString`](../../ilinestring/) το αποτέλεσμα είναι ισοδύναμο με αυτό το αντικείμενο. Εάν αυτό το αντικείμενο είναι [`ICircularString`](../../icircularstring/) το αποτέλεσμα είναι η κυκλική ακολουθία που γραμμικοποιείται με την καθορισμένη *tolerance*. Εάν αυτό το αντικείμενο είναι [`ICompoundCurve`](../../icompoundcurve/) - όλες οι καμπύλες από αυτό γραμμικοποιούνται και στη συνέχεια ενώνται σε ένα [`ILineString`](../../ilinestring/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | `ανοχή` είναι μικρότερη ή ίση με `0`. |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


