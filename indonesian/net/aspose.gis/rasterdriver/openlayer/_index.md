---
title: "RasterDriver.OpenLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "RasterDriver metode. Membuka lapisan untuk dibaca"
type: docs
weight: 20
url: /id/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Membuka lapisan untuk dibaca.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |
| opsi | RasterDriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan raster (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Membuka lapisan untuk dibaca.

```csharp
public RasterLayer OpenLayer(string path)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan raster (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Membuka lapisan untuk dibaca.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | AbstractPath | Jalur ke file. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jalur adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan raster (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Membuka lapisan untuk dibaca.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jalur | String | Jalur ke file. |
| opsi | RasterDriverOptions | Opsi khusus driver. |

### Nilai Kembali

Sebuah instance dari [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk driver ini. |
| ArgumentNullException | Jalur adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| NotSupportedException | Driver tidak dapat membuka lapisan raster (lihat [`CanOpenLayers`](../canopenlayers/)). |

### Lihat Juga

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


