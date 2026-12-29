---
title: "RasterLayer.GetSpatialPoint"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode RasterLayer. Mengonversi kolom dan baris yang ditentukan ke koordinat spasial"
type: docs
weight: 150
url: /id/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Mengonversi kolom dan baris yang ditentukan ke koordinat spasial.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| cellX | Int32 | Nilai untuk kolom (koordinat-x). Penomoran dimulai dari 0. |
| cellY | Int32 | Nilai untuk baris (koordinat-y). Penomoran dimulai dari 0. |

### Nilai Kembali

Mengembalikan koordinat-x dari sudut kiri atas berdasarkan kolom dan baris.

## Catatan

Jika salah satu parameter diberikan di luar jangkauan dimensi masing‑masing raster, maka akan mengembalikan koordinat di luar raster dengan asumsi grid raster berlaku di luar batas raster.

### Lihat Juga

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


