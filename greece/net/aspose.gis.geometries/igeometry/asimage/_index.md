---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "IGeometry μέθοδος. Εξάγετε αυτή τη γεωμετρία σε μια αναπαράσταση εικόνας"
type: docs
weight: 110
url: /el/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| outputPath | AbstractPath | Διαδρομή προς την έξοδο εικόνας. |
| width | Μέτρηση | Πλάτος του χάρτη. |
| height | Μέτρηση | Ύψος του χάρτη. |
| renderer | Renderer | Renderer προς χρήση. |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Οποιοδήποτε όρισμα `null`. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Σφάλμα κατά την επεξεργασία ή ανάγνωση δεδομένων GIS. |
| ArgumentException | Η μονάδα του πλάτους ή του ύψους είναι !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Το πλάτος ή το ύψος είναι αρνητικό ή μηδέν. |

### Δείτε επίσης

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| outputPath | String | Διαδρομή προς την έξοδο εικόνας. |
| width | Μέτρηση | Πλάτος του χάρτη. |
| height | Μέτρηση | Ύψος του χάρτη. |
| renderer | Renderer | Renderer προς χρήση. |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Οποιοδήποτε όρισμα `null`. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Σφάλμα κατά την επεξεργασία ή ανάγνωση δεδομένων GIS. |
| ArgumentException | Η μονάδα του πλάτους ή του ύψους είναι !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Το πλάτος ή το ύψος είναι αρνητικό ή μηδέν. |

### Δείτε επίσης

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Εξάγει αυτή τη γεωμετρία σε αναπαράσταση εικόνας.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| width | Μέτρηση | Πλάτος του χάρτη. |
| height | Μέτρηση | Ύψος του χάρτη. |
| renderer | Renderer | Renderer προς χρήση. |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |

### Τιμή επιστροφής

Η εικόνα ως ροή

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Οποιοδήποτε όρισμα `null`. |
| IOException | Παρουσιάστηκε σφάλμα I/O. |
| [GisException](../../../aspose.gis/gisexception/) | Σφάλμα κατά την επεξεργασία ή ανάγνωση δεδομένων GIS. |
| ArgumentException | Η μονάδα του πλάτους ή του ύψους είναι !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | Το πλάτος ή το ύψος είναι αρνητικό ή μηδέν. |

### Δείτε επίσης

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


