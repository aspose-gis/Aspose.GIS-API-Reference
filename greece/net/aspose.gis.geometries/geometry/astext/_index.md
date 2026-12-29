---
title: "Geometry.AsText"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Μετατρέπει αυτή τη γεωμετρία στην αναπαράσταση WellKnown Text της."
type: docs
weight: 130
url: /el/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Text.

```csharp
public string AsText()
```

### Τιμή επιστροφής

Αναπαράσταση Well-Known Text αυτής της γεωμετρίας.

## Σχόλια

Η έξοδος αυτής της μεθόδου είναι σε παραλλαγή Iso WKT. Η προεπιλεγμένη αριθμητική μορφή είναι [`General`](../../../aspose.gis/numericformat/general/) (με ακρίβεια "0").

### Δείτε επίσης

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
| NotSupportedException | Η Geometry δεν μπορεί να αναπαρασταθεί στην ζητούμενη παραλλαγή WKT. Αυτό συμβαίνει όταν το [`HasCurveGeometry`](../hascurvegeometry/) της γεωμετρίας είναι `true` και η παραλλαγή WKT είναι SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* δεν είναι έγκυρο [`WktVariant`](../../wktvariant/). |

## Σχόλια

Η προεπιλεγμένη αριθμητική μορφή είναι [`General`](../../../aspose.gis/numericformat/general/) (με ακρίβεια "0").

### Δείτε επίσης

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


