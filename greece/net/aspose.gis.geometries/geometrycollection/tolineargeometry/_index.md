---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "GeometryCollection μέθοδος. Επιστρέφει μια προσεγγιστική ή ισοδύναμη μη καμπυλωτή έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη ανοχή"
type: docs
weight: 220
url: /el/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την προεπιλεγμένη `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Τιμή επιστροφής

Μια γεωμετρία που δεν έχει γεωμετρίες καμπύλης. Αυτό είναι το ισοδύναμο του [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) με την προεπιλεγμένη `tolerance`. Η τιμή της προεπιλεγμένης `tolerance` εξαρτάται από το [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) αυτής της γεωμετρίας:  Για προβλεπόμενο SRS η ανοχή είναι 0.001 μέτρα (σε μονάδες SRS)  Για γεωγραφικό SRS η ανοχή είναι `1e-5` μοίρες (σε μονάδες SRS)  Για άγνωστο SRS η ανοχή είναι `1e-5` Για περισσότερες λεπτομέρειες σχετικά με τις εφαρμοζόμενες μετασχηματισμούς ανατρέξτε στην προδιαγραφή του [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Επιστρέφει προσεγγιστική ή ισοδύναμη μη-καμπύλη έκδοση αυτής της γεωμετρίας χρησιμοποιώντας την καθορισμένη `tolerance`.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ανοχή | Double | Η `tolerance` προς χρήση. Το αποτέλεσμα εγγυάται ότι είναι μικρότερο από `tolerance` από την καμπυλωτή γεωμετρία. |

### Τιμή επιστροφής

Μια γεωμετρία που δεν έχει γεωμετρίες καμπύλης. Εφαρμόζονται οι ακόλουθοι μετασχηματισμοί: Τα CircularStrings γραμμικοποιούνται (μετατρέπονται σε LineStrings με την καθορισμένη *tolerance*) Τα CompoundCurves ενώνονται σε `LineString`s Τα CurvePolygons μετατρέπονται σε Polygons Τα MultiCurves μετατρέπονται σε MultiCurves Τα MultiSurfaces μετατρέπονται σε MultiPolygons  Ως αποτέλεσμα, το [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) της εξόδου γεωμετρίας είναι `false`.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentOutOfRangeException | `ανοχή` είναι μικρότερη ή ίση με `0`. |
| InvalidOperationException | Αυτή η γεωμετρία είναι άκυρη με τέτοιο τρόπο, ώστε η λειτουργία να μην μπορεί να ολοκληρωθεί. |

### Δείτε επίσης

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


