---
title: "Geometry.AsBinary"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Geometry. Μεταφράζει αυτή τη γεωμετρία στην αναπαράσταση WellKnown Binary της"
type: docs
weight: 110
url: /el/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Binary.

```csharp
public byte[] AsBinary()
```

### Τιμή επιστροφής

Αναπαράσταση Well-Known Binary αυτής της γεωμετρίας.

## Σχόλια

Η έξοδος αυτής της μεθόδου είναι σε παραλλαγή Iso WKB.

### Δείτε επίσης

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

Μετατρέπει αυτή τη γεωμετρία στην αναπαράστασή της Well-Known Binary.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| παραλλαγή | WkbVariant | Παραλλαγή Well-Known Binary για χρήση. |

### Τιμή επιστροφής

Αναπαράσταση Well-Known Binary αυτής της γεωμετρίας.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| NotSupportedException | Η Geometry δεν μπορεί να αναπαρασταθεί στην αιτούμενη παραλλαγή WKB. Αυτή τη στιγμή αυτό συμβαίνει όταν το [`HasCurveGeometry`](../hascurvegeometry/) της γεωμετρίας είναι `true` και η παραλλαγή WKB είναι SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *παραλλαγή* δεν είναι έγκυρη [`WkbVariant`](../../wkbvariant/). |

### Δείτε επίσης

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


