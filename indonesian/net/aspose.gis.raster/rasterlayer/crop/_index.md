---
title: "RasterLayer.Crop"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode RasterLayer. Memotong lapisan raster menggunakan bentuk dan masker pita"
type: docs
weight: 110
url: /id/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Memotong lapisan raster menggunakan bentuk (dan masker pita).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| geometri | IGeometry | Geometri mewakili bentuk. |
| masker | Double[] | Masker untuk lapisan potongan |

### Nilai Kembali

Lapisan raster yang dipotong. Jika tidak ada perpotongan yang ditemukan, mengembalikan `null`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tidak boleh null. Nama parameter: geometry. |
| NotSupportedException | Argumen tidak boleh berbeda dari poligon atau permukaan. Nama parameter: geometry. |
| InvalidOperationException | Lapisan asli tidak boleh menjadi CropRasterLayer lain. |
| [GisException](../../../aspose.gis/gisexception/) | Kesalahan saat memotong lapisan. |

### Lihat Juga

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Memotong lapisan raster menggunakan masker pita).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| masker | Double[] | Masker untuk lapisan potongan |

### Nilai Kembali

Lapisan raster yang dipotong. Jika tidak ada perpotongan yang ditemukan, mengembalikan `null`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException |  |

### Lihat Juga

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


