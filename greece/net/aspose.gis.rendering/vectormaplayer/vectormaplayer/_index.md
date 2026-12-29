---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "VectorMapLayer κατασκευαστής. Δημιουργεί νέα παρουσία με προεπιλεγμένο symbolizer"
type: docs
weight: 10
url: /el/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Δημιουργεί νέα παρουσία με προεπιλεγμένο symbolizer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Ακολουθία χαρακτηριστικών. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Δημιουργεί νέα παρουσία με προεπιλεγμένο symbolizer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Ακολουθία χαρακτηριστικών. |
| symbolizer | VectorSymbolizer | Symbolizer που θα χρησιμοποιηθεί για την απόδοση του στρώματος. Εάν `null`, θα χρησιμοποιηθεί το προεπιλεγμένο symbolizer. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Δημιουργεί νέα παρουσία με προεπιλεγμένο symbolizer.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Ακολουθία χαρακτηριστικών. |
| symbolizer | VectorSymbolizer | Symbolizer που θα χρησιμοποιηθεί για την απόδοση του στρώματος. Εάν `null`, θα χρησιμοποιηθεί το προεπιλεγμένο symbolizer. |
| labeling | Labeling | Ετικετοποίηση για χρήση στην επισήμανση χαρακτηριστικών στο επίπεδο. Εάν `null`, θα χρησιμοποιηθεί η προεπιλεγμένη [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Καθορίζει μια τιμή για μια πηγή χωρικής αναφοράς (layer\sequence) εάν λείπει. Θα χρησιμοποιηθεί το προεπιλεγμένο **null**. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Δημιουργεί νέα παρουσία με προεπιλεγμένο symbolizer.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| στρώση | VectorLayer | Διανυσματικό επίπεδο. |
| keepOpen | Boolean | `true` για να αφήσετε το στρώμα ανοιχτό μετά την απελευθέρωση του αντικειμένου [`VectorMapLayer`](../); διαφορετικά, `false`. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Δημιουργεί νέα παρουσία.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| στρώση | VectorLayer | Διανυσματικό επίπεδο. |
| symbolizer | VectorSymbolizer | Symbolizer που θα χρησιμοποιηθεί για την απόδοση του στρώματος. Εάν `null`, θα χρησιμοποιηθεί το προεπιλεγμένο symbolizer. |
| keepOpen | Boolean | `true` για να αφήσετε το στρώμα ανοιχτό μετά την απελευθέρωση του αντικειμένου [`VectorMapLayer`](../); διαφορετικά, `false`. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Δημιουργεί νέα παρουσία.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| στρώση | VectorLayer | Διανυσματικό επίπεδο. |
| symbolizer | VectorSymbolizer | Symbolizer που θα χρησιμοποιηθεί για την απόδοση του στρώματος. Εάν `null`, θα χρησιμοποιηθεί το προεπιλεγμένο symbolizer. |
| labeling | Labeling | Ετικετοποίηση για χρήση στην επισήμανση χαρακτηριστικών στο επίπεδο. Εάν `null`, θα χρησιμοποιηθεί η προεπιλεγμένη [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| keepOpen | Boolean | `true` για να αφήσετε το στρώμα ανοιχτό μετά την απελευθέρωση του αντικειμένου [`VectorMapLayer`](../); διαφορετικά, `false`. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Δημιουργεί νέα παρουσία.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| στρώση | VectorLayer | Διανυσματικό επίπεδο. |
| symbolizer | VectorSymbolizer | Symbolizer που θα χρησιμοποιηθεί για την απόδοση του στρώματος. Εάν `null`, θα χρησιμοποιηθεί το προεπιλεγμένο symbolizer. |
| labeling | Labeling | Ετικετοποίηση για χρήση στην επισήμανση χαρακτηριστικών στο επίπεδο. Εάν `null`, θα χρησιμοποιηθεί η προεπιλεγμένη [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Καθορίζει μια τιμή για μια πηγή χωρικής αναφοράς (layer\sequence) εάν λείπει. Θα χρησιμοποιηθεί το προεπιλεγμένο **null**. |
| keepOpen | Boolean | `true` για να αφήσετε το στρώμα ανοιχτό μετά την απελευθέρωση του αντικειμένου [`VectorMapLayer`](../); διαφορετικά, `false`. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


