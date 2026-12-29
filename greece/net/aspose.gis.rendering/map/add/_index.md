---
title: "Map.Add"
second_title: "Aspose.GIS για .NET Αναφορά API"
description: "Μέθοδος Map. Δημιουργεί ένα VectorMapLayer με προεπιλεγμένο συμβολιστή και το προσθέτει στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης"
type: docs
weight: 110
url: /el/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Δημιουργεί ένα [`VectorMapLayer`](../../vectormaplayer/) με προεπιλεγμένο συμβολιστή και το προσθέτει στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| layer | VectorLayer | Ένα διανυσματικό επίπεδο για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` για να παραμείνει το διανυσματικό επίπεδο ανοιχτό μετά την απελευθέρωση του αντικειμένου [`Map`](../); `false` για να απελευθερωθεί το επίπεδο. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../../vectormaplayer/) στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| layer | VectorLayer | Ένα διανυσματικό επίπεδο για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |
| keepOpen | Boolean | `true` για να παραμείνει το διανυσματικό επίπεδο ανοιχτό μετά την απελευθέρωση του αντικειμένου [`Map`](../); `false` για να απελευθερωθεί το επίπεδο. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../../vectormaplayer/) στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| layer | VectorLayer | Ένα διανυσματικό επίπεδο για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |
| labeling | Labeling | Ετικετοποίηση για χρήση στην επισήμανση χαρακτηριστικών στο επίπεδο. Εάν `null`, θα χρησιμοποιηθεί η προεπιλεγμένη [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| keepOpen | Boolean | `true` για να παραμείνει το επίπεδο ανοιχτό μετά την απελευθέρωση του αντικειμένου [`Map`](../); διαφορετικά, `false`. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../../vectormaplayer/) στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| layer | VectorLayer | Ένα διανυσματικό επίπεδο για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |
| labeling | Labeling | Ετικετοποίηση για χρήση στην επισήμανση χαρακτηριστικών στο επίπεδο. Εάν `null`, θα χρησιμοποιηθεί η προεπιλεγμένη [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |
| defaultReferenceSystem | SpatialReferenceSystem | Καθορίζει μια τιμή για μια πηγή χωρικής αναφοράς (layer\sequence) εάν λείπει. Θα χρησιμοποιηθεί το προεπιλεγμένο **null**. |
| keepOpen | Boolean | `true` για να παραμείνει το επίπεδο ανοιχτό μετά την απελευθέρωση του αντικειμένου [`Map`](../); διαφορετικά, `false`. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../../vectormaplayer/) στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Μια ακολουθία χαρακτηριστικών για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η ακολουθία χαρακτηριστικών είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../../vectormaplayer/) στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Μια ακολουθία χαρακτηριστικών για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Ένας symbolizer για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος symbolizer. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η ακολουθία χαρακτηριστικών είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Δημιουργεί και προσθέτει ένα [`VectorMapLayer`](../../vectormaplayer/) στο χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Μια ακολουθία χαρακτηριστικών για αναπαράσταση από το [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Ένας συμβολιστής για χρήση στην απόδοση. |
| labeling | Labeling | Ετικετοποίηση για χρήση στην επισήμανση χαρακτηριστικών στο επίπεδο. Εάν `null`, θα χρησιμοποιηθεί το [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/). |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Η ακολουθία χαρακτηριστικών είναι `null`. |

### Δείτε επίσης

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Προσθέτει ένα επίπεδο στον χάρτη. Τα επίπεδα αποδίδονται με τη σειρά προσθήκης.

```csharp
public void Add(MapLayer mapLayer)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| mapLayer | MapLayer | Το επίπεδο που θα προστεθεί. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το όρισμα είναι `null`. |

### Δείτε επίσης

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Δημιουργεί ένα [`RasterMapLayer`](../../rastermaplayer/) με προεπιλεγμένο χρωματοποιητή και το προσθέτει στο χάρτη.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| layer | RasterLayer | Ένα διανυσματικό επίπεδο για αναπαράσταση από το [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| colorizer | RasterColorizer | Ένας χρωματοποιητής για χρήση στην απόδοση. Εάν `null`, χρησιμοποιείται ο προεπιλεγμένος χρωματοποιητής. |
| keepOpen | Boolean | `true` για να παραμείνει το raster επίπεδο ανοιχτό μετά την απελευθέρωση του αντικειμένου [`Map`](../); `false` για να απελευθερωθεί το επίπεδο. |

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| ArgumentNullException | Το επίπεδο είναι `null`. |

### Δείτε επίσης

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


