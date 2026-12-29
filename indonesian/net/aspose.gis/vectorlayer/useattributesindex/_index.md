---
title: "VectorLayer.UseAttributesIndex"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Memuat indeks atribut untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti WhereGreater. Jika indeks tidak ada, buat terlebih dahulu. Gunakan forceRebuild untuk memaksa pembuatan ulang indeks."
type: docs
weight: 200
url: /id/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Memuat indeks atribut untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereGreater`](../../featuressequence/wheregreater/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indexPath | String | Jalur ke file indeks. |
| attributeName | String | Nama atribut untuk membuat indeks. |
| forceRebuild | Boolean | Apakah akan membuat ulang indeks meskipun sudah ada. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Atribut dengan nama tersebut tidak ada di lapisan. |
| IOException | Terjadi kesalahan I/O. |
| InvalidOperationException | Indeks untuk atribut yang ditentukan sudah dimuat untuk lapisan ini. |
| [GisException](../../gisexception/) | File ada dan bukan file indeks atribut yang dibuat oleh Aspose.GIS. |

### Lihat Juga

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Memuat indeks atribut untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereGreater`](../../featuressequence/wheregreater/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indexPath | AbstractPath | Jalur ke file indeks. |
| attributeName | String | Nama atribut untuk membuat indeks. |
| forceRebuild | Boolean | Apakah akan membuat ulang indeks meskipun sudah ada. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Atribut dengan nama tersebut tidak ada di lapisan. |
| IOException | Terjadi kesalahan I/O. |
| InvalidOperationException | Indeks untuk atribut yang ditentukan sudah dimuat untuk lapisan ini. |
| [GisException](../../gisexception/) | File ada dan bukan file indeks atribut yang dibuat oleh Aspose.GIS. |

### Lihat Juga

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


