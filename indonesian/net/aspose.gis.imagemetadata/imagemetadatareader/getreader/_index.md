---
title: "ImageMetadataReader.GetReader"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode ImageMetadataReader. Membuat sebuah instance pembaca untuk tag EXIF"
type: docs
weight: 10
url: /id/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

Membuat instance pembaca untuk tag EXIF

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| fileName | String | Nama lengkap file gambar. |

### Nilai Kembali

Instansi pembaca metadata

## Catatan

File gambar akan dikunci untuk perubahan sampai Dispose pembaca dijalankan.

### Lihat Juga

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

Membuat instance pembaca untuk tag EXIF

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| stream | Stream | Aliran sumber data gambar |

### Nilai Kembali

Instansi pembaca metadata

## Catatan

Penting untuk tidak menutup aliran sumber sampai Dispose pembaca dijalankan.

### Lihat Juga

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


