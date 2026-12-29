---
title: "VectorLayer.NearestTo"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Mendapatkan fitur terdekat ke koordinat yang diberikan"
type: docs
weight: 170
url: /id/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Mendapatkan fitur terdekat ke koordinat yang diberikan.

```csharp
public Feature NearestTo(double x, double y)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| x | Double | X dari koordinat. |
| y | Double | Y dari koordinat. |

### Nilai Kembali

Fitur terdekat ke koordinat yang diberikan.

### Lihat Juga

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Mendapatkan fitur terdekat ke titik yang diberikan.

```csharp
public Feature NearestTo(IPoint point)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| IPoint | Titik yang akan ditambahkan. | Titik. |

### Nilai Kembali

Fitur terdekat ke titik yang diberikan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Titik bernilai `null`. |
| ArgumentException | Titik kosong atau tidak valid. |

### Lihat Juga

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


