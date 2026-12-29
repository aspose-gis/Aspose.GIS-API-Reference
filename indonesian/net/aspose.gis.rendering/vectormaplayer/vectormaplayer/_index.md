---
title: "VectorMapLayer.VectorMapLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Konstruktor VectorMapLayer. Membuat instance baru dengan symbolizer default"
type: docs
weight: 10
url: /id/net/aspose.gis.rendering/vectormaplayer/vectormaplayer/
---
## VectorMapLayer(FeaturesSequence) {#constructor}

Membuat instance baru dengan simbolizer default.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer) {#constructor_1}

Membuat instance baru dengan simbolizer default.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender lapisan. Jika `null`, symbolizer default akan digunakan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(FeaturesSequence, VectorSymbolizer, Labeling, SpatialReferenceSystem) {#constructor_2}

Membuat instance baru dengan simbolizer default.

```csharp
public VectorMapLayer(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, 
    Labeling labeling, SpatialReferenceSystem defaultReferenceSystem = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender lapisan. Jika `null`, symbolizer default akan digunakan. |
| labeling | Labeling | Labeling yang digunakan untuk memberi label pada fitur di lapisan. Jika `null`, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) default akan digunakan. |
| defaultReferenceSystem | SpatialReferenceSystem | Menentukan nilai untuk referensi spasial sumber (layer\sequence) jika tidak ada. **null** default akan digunakan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, bool) {#constructor_6}

Membuat instance baru dengan simbolizer default.

```csharp
public VectorMapLayer(VectorLayer layer, bool keepOpen = true)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lapisan | VectorLayer | Lapisan vektor. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan tetap terbuka setelah objek [`VectorMapLayer`](../) dibuang; jika tidak, `false`. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, bool) {#constructor_5}

Membuat instance baru.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = true)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lapisan | VectorLayer | Lapisan vektor. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender lapisan. Jika `null`, symbolizer default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan tetap terbuka setelah objek [`VectorMapLayer`](../) dibuang; jika tidak, `false`. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, bool) {#constructor_4}

Membuat instance baru.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = true)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lapisan | VectorLayer | Lapisan vektor. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender lapisan. Jika `null`, symbolizer default akan digunakan. |
| labeling | Labeling | Labeling yang digunakan untuk memberi label pada fitur di lapisan. Jika `null`, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan tetap terbuka setelah objek [`VectorMapLayer`](../) dibuang; jika tidak, `false`. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)

---

## VectorMapLayer(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#constructor_3}

Membuat instance baru.

```csharp
public VectorMapLayer(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = true)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lapisan | VectorLayer | Lapisan vektor. |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender lapisan. Jika `null`, symbolizer default akan digunakan. |
| labeling | Labeling | Labeling yang digunakan untuk memberi label pada fitur di lapisan. Jika `null`, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) default akan digunakan. |
| defaultReferenceSystem | SpatialReferenceSystem | Menentukan nilai untuk referensi spasial sumber (layer\sequence) jika tidak ada. **null** default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan tetap terbuka setelah objek [`VectorMapLayer`](../) dibuang; jika tidak, `false`. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../vectormaplayer/)
* assembly [Aspose.GIS](../../../)


