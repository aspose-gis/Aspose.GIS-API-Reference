---
title: "Kelas AbstractPath"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.AbstractPath. AbstractPath adalah kelas dasar untuk kelas-kelas yang menentukan lokasi unik dalam lingkungan yang mirip dengan sistem berkas seperti sistem berkas lokal, penyimpanan berkas remote, atau arsip ZIP, antara lain."
type: docs
weight: 10
url: /id/net/aspose.gis/abstractpath/
---
## AbstractPath class

`AbstractPath` adalah kelas dasar untuk kelas-kelas yang menentukan lokasi unik dalam lingkungan yang mirip dengan sistem berkas, seperti sistem berkas lokal, penyimpanan berkas remote, atau arsip ZIP, di antara lainnya.

```csharp
public abstract class AbstractPath
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| abstract [Location](../../aspose.gis/abstractpath/location/) { get; } | Mendapatkan representasi string dari lokasi `AbstractPath` ini. |
| abstract [Separator](../../aspose.gis/abstractpath/separator/) { get; } | Mendapatkan karakter pemisah yang digunakan untuk memisahkan tingkat direktori pada string [`Location`](./location/). |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [FromLocalPath](../../aspose.gis/abstractpath/fromlocalpath/)(string) | Membuat sebuah `AbstractPath` yang mewakili lokasi pada sistem berkas lokal. |
| static [FromStream](../../aspose.gis/abstractpath/fromstream/)(Stream) | Membuat sebuah `AbstractPath` dari Stream. |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Menggabungkan `AbstractPath` ini dengan komponen jalur yang ditentukan. |
| abstract [Delete](../../aspose.gis/abstractpath/delete/)() | Menghapus file yang ditunjuk oleh jalur ini. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Mengembalikan ekstensi dari `AbstractPath` ini. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Mengembalikan nama berkas dan ekstensi dari `AbstractPath` ini. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Mengembalikan nama berkas dari `AbstractPath` ini tanpa ekstensi. |
| abstract [IsFile](../../aspose.gis/abstractpath/isfile/)() | Mendapatkan nilai yang menunjukkan apakah jalur ini menunjuk ke file yang ada dan dapat dibuka untuk membaca. |
| abstract [ListDirectory](../../aspose.gis/abstractpath/listdirectory/)() | Mengembalikan jalur yang berada di dalam `AbstractPath` ini, jika itu adalah direktori. |
| abstract [Open](../../aspose.gis/abstractpath/open/)(FileAccess) | Membuka `AbstractPath` ini sebagai berkas. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Mengembalikan `AbstractPath` baru dengan ekstensi berkas yang diubah ke nilai yang ditentukan. |

## Catatan

Sebuah `AbstractPath` dapat menentukan lokasi pada sistem berkas lokal, lokasi pada sistem berkas remote, atau penyimpanan eksternal seperti Azure Blob storage, dan sebagainya. Lokasi tersebut dapat menunjuk ke objek mirip berkas yang ada atau tidak ada, objek mirip direktori, atau memiliki arti lain yang masuk akal bagi lingkungan tempatnya berada. Sebagai contoh, sebuah turunan `AbstractPath` yang mewakili lokasi pada sistem berkas lokal dapat menunjuk ke berkas yang ada, direktori, atau ke tempat dalam sistem berkas yang belum dibuat. Untuk membuat penyimpanan mirip sistem berkas baru tersedia bagi `Aspose.GIS`, Anda harus mewarisi kelas ini dan mengimplementasikan metode abstraknya.

### Lihat Juga

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


