---
title: "Kelas ImageMetadataReader"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader kelas. Kelas untuk mengedit dan menambahkan beberapa tag EXIF"
type: docs
weight: 3080
url: /id/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Kelas untuk mengedit, menambahkan beberapa tag EXIF

```csharp
public class ImageMetadataReader : IDisposable
```

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Membuat instance pembaca untuk tag EXIF |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Membuat instance pembaca untuk tag EXIF |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Implementasi publik pola Dispose yang dapat dipanggil oleh konsumen. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Mengekstrak semua tag EXIF yang didukung |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Menyimpan perubahan ke aliran terpisah |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Simpan ke file baru karena file asli terkunci untuk perubahan |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Menyimpan perubahan ke aliran terpisah |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Simpan ke file baru karena file asli terkunci untuk perubahan |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Menyimpan tag EXIF Artist, menambahkan atau menimpa data. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Menyimpan tag EXIF ImageDescription, menambahkan atau menimpa data. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Menyimpan tag EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude dan GPSLongitude, menambahkan atau menimpa data. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Menyimpan tag EXIF ImageWidth dan ImageHeight, menambahkan atau menimpa data. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Menyimpan tag EXIF ModifyDate (DataTime), menambahkan atau menimpa data. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Ia mencoba menemukan tag EXIF Artist, jika tag tidak ditemukan maka mengembalikan null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Ia mencoba menemukan tag EXIF ImageDescription, jika tag tidak ditemukan maka mengembalikan null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Ia mencoba menemukan sekumpulan tag EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, jika tag tidak ada maka mengembalikan null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Ia mencoba menemukan sekumpulan tag EXIF ImageWidth dan ImageHeight, jika tag tidak ada maka mengembalikan null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Ia mencoba menemukan tag EXIF ModifyDate (DataTime), jika tag tidak ditemukan maka mengembalikan nilai default DataTime |

### Lihat Juga

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


