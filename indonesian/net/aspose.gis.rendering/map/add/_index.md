---
title: "Map.Add"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Map. Membuat VectorMapLayer dengan simbolizer default dan menambahkannya ke peta. Lapisan dirender sesuai urutan penambahan"
type: docs
weight: 110
url: /id/net/aspose.gis.rendering/map/add/
---
## Add(VectorLayer, bool) {#add_8}

Membuat sebuah [`VectorMapLayer`](../../vectormaplayer/) dengan simbolizer default dan menambahkannya ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(VectorLayer layer, bool keepOpen = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| layer | VectorLayer | Sebuah lapisan vektor untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |
| keepOpen | Boolean | `true` untuk membiarkan lapisan vektor tetap terbuka setelah objek [`Map`](../) dibuang; `false` untuk membuang lapisan tersebut. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, bool) {#add_7}

Membuat dan menambahkan sebuah [`VectorMapLayer`](../../vectormaplayer/) ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, bool keepOpen = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| layer | VectorLayer | Sebuah lapisan vektor untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan vektor tetap terbuka setelah objek [`Map`](../) dibuang; `false` untuk membuang lapisan tersebut. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, bool) {#add_6}

Membuat dan menambahkan sebuah [`VectorMapLayer`](../../vectormaplayer/) ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    bool keepOpen = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| layer | VectorLayer | Sebuah lapisan vektor untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |
| labeling | Labeling | Labeling yang digunakan untuk memberi label pada fitur di lapisan. Jika `null`, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan tetap terbuka setelah objek [`Map`](../) dibuang; jika tidak, `false`. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) {#add_5}

Membuat dan menambahkan sebuah [`VectorMapLayer`](../../vectormaplayer/) ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(VectorLayer layer, VectorSymbolizer symbolizer, Labeling labeling, 
    SpatialReferenceSystem defaultReferenceSystem, bool keepOpen = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| layer | VectorLayer | Sebuah lapisan vektor untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |
| labeling | Labeling | Labeling yang digunakan untuk memberi label pada fitur di lapisan. Jika `null`, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) default akan digunakan. |
| defaultReferenceSystem | SpatialReferenceSystem | Menentukan nilai untuk referensi spasial sumber (layer\sequence) jika tidak ada. **null** default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan tetap terbuka setelah objek [`Map`](../) dibuang; jika tidak, `false`. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence) {#add}

Membuat dan menambahkan sebuah [`VectorMapLayer`](../../vectormaplayer/) ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(FeaturesSequence featuresSequence)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Urutan fitur adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer) {#add_1}

Membuat dan menambahkan sebuah [`VectorMapLayer`](../../vectormaplayer/) ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Symbolizer yang digunakan untuk merender. Jika `null`, symbolizer default akan digunakan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Urutan fitur adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(FeaturesSequence, VectorSymbolizer, Labeling) {#add_2}

Membuat dan menambahkan sebuah [`VectorMapLayer`](../../vectormaplayer/) ke peta. Lapisan dirender sesuai urutan penambahan.

```csharp
public void Add(FeaturesSequence featuresSequence, VectorSymbolizer symbolizer, Labeling labeling)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| featuresSequence | FeaturesSequence | Urutan fitur untuk direpresentasikan oleh [`VectorMapLayer`](../../vectormaplayer/). |
| symbolizer | VectorSymbolizer | Simbolizer yang digunakan untuk merender. |
| labeling | Labeling | Labeling yang digunakan untuk memberi label pada fitur di lapisan. Jika `null`, [`NullLabeling`](../../../aspose.gis.rendering.labelings/nulllabeling/) akan digunakan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Urutan fitur adalah `null`. |

### Lihat Juga

* class [FeaturesSequence](../../../aspose.gis/featuressequence/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Labeling](../../../aspose.gis.rendering.labelings/labeling/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(MapLayer) {#add_4}

Menambahkan lapisan ke peta. Lapisan dirender dalam urutan penambahan.

```csharp
public void Add(MapLayer mapLayer)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| mapLayer | MapLayer | Lapisan yang akan ditambahkan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* class [MapLayer](../../maplayer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Add(RasterLayer, RasterColorizer, bool) {#add_3}

Membuat sebuah [`RasterMapLayer`](../../rastermaplayer/) dengan colorizer default dan menambahkannya ke peta.

```csharp
public void Add(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| layer | RasterLayer | Sebuah lapisan vektor untuk direpresentasikan oleh [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/). |
| colorizer | RasterColorizer | Colorizer yang digunakan untuk merender. Jika `null`, colorizer default akan digunakan. |
| keepOpen | Boolean | `true` untuk membiarkan lapisan raster tetap terbuka setelah objek [`Map`](../) dibuang; `false` untuk membuang lapisan tersebut. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Lapisan adalah `null`. |

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


