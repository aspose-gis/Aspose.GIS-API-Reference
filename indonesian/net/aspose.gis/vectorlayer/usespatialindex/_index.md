---
title: "VectorLayer.UseSpatialIndex"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Memuat indeks spasial untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti WhereIntersects dan NearestTo. Jika indeks tidak ada, buat terlebih dahulu. Gunakan forceRebuild untuk memaksa pembuatan ulang indeks"
type: docs
weight: 210
url: /id/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Memuat indeks spasial untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereIntersects`](../../featuressequence/whereintersects/) dan [`NearestTo`](../nearestto/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indexPath | String | Jalur ke file indeks. |
| forceRebuild | Boolean | Apakah akan membuat ulang indeks meskipun sudah ada. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Path adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| InvalidOperationException | Indeks spasial sudah dimuat untuk lapisan ini. |
| [GisException](../../gisexception/) | File ada dan bukan file indeks spasial yang dibuat oleh Aspose.GIS. |

### Lihat Juga

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Memuat indeks spasial untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereIntersects`](../../featuressequence/whereintersects/) dan [`NearestTo`](../nearestto/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indexPath | AbstractPath | Jalur ke file indeks. |
| forceRebuild | Boolean | Apakah akan membuat ulang indeks meskipun sudah ada. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Path adalah `null`. |
| IOException | Terjadi kesalahan I/O. |
| InvalidOperationException | Indeks spasial sudah dimuat untuk lapisan ini. |
| [GisException](../../gisexception/) | File ada dan bukan file indeks spasial yang dibuat oleh Aspose.GIS. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


