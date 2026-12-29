---
title: "IGeometry.AsText"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Μετατρέπει αυτή τη γεωμετρία στην αναπαράσταση WellKnown Text"
type: docs
weight: 120
url: /el/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text.

```csharp
public string AsText()
```

### Τιμή επιστροφής

Αναπαράσταση Well-Known Text αυτής της γεωμετρίας.

## Σχόλια

Η έξοδος αυτής της μεθόδου είναι σε μορφή Iso WKT.

### Δείτε επίσης

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text.

```csharp
public string AsText(WktVariant variant)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| παραλλαγή | WktVariant | Παραλλαγή Well-Known Text προς χρήση. |

### Τιμή επιστροφής

Αναπαράσταση Well-Known Text αυτής της γεωμετρίας.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Η γεωμετρία δεν υποστηρίζεται από το ζητούμενο WKT variant. Οι ακόλουθες γεωμετρίες υποστηρίζονται μόνο από το Iso WKT variant: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) Όλες οι άλλες γεωμετρίες υποστηρίζονται από οποιοδήποτε WKT variant. |
| ArgumentOutOfRangeException | *variant* δεν είναι έγκυρο [`WktVariant`](../../wktvariant/). |

### Δείτε επίσης

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| παραλλαγή | WktVariant | Παραλλαγή Well-Known Text προς χρήση. |
| format | NumericFormat | Μορφή συντεταγμένων για μετατροπή σε συμβολοσειρά. Δείτε το [`NumericFormat`](../../../aspose.gis/numericformat/) για να το λάβετε. |

### Τιμή επιστροφής

Αναπαράσταση Well-Known Text αυτής της γεωμετρίας.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Η Geometry δεν μπορεί να αναπαρασταθεί στην ζητούμενη παραλλαγή WKT. Αυτό συμβαίνει όταν το [`HasCurveGeometry`](../hascurvegeometry/) της γεωμετρίας είναι `true` και η παραλλαγή WKT είναι SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* δεν είναι έγκυρο [`WktVariant`](../../wktvariant/). |

### Δείτε επίσης

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


