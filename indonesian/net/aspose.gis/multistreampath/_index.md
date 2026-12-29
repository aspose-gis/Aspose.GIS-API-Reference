---
title: "Kelas MultiStreamPath"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.MultiStreamPath class. Kelas ini bekerja dengan format yang berisi beberapa file"
type: docs
weight: 3430
url: /id/net/aspose.gis/multistreampath/
---
## MultiStreamPath class

Kelas ini bekerja dengan format yang berisi beberapa file.

```csharp
public class MultiStreamPath : AbstractPath, IDisposable
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [MultiStreamPath](multistreampath/)(string, Dictionary&lt;string, Stream&gt;) | Buat sebuah instance dari `MultiStreamPath`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| override [Location](../../aspose.gis/multistreampath/location/) { get; } | Mendapatkan representasi string dari lokasi `AbstractPath` ini. |
| override [Separator](../../aspose.gis/multistreampath/separator/) { get; } | Mendapatkan karakter pemisah yang digunakan untuk memisahkan tingkat direktori pada string [`Location`](./location/). |
| [StreamSet](../../aspose.gis/multistreampath/streamset/) { get; } | Sekumpulan aliran nyata yang dipetakan ke nama file. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| virtual [Combine](../../aspose.gis/abstractpath/combine/)(string) | Menggabungkan [`AbstractPath`](../abstractpath/) ini dengan komponen jalur yang ditentukan. |
| override [Delete](../../aspose.gis/multistreampath/delete/)() | Menghapus file yang ditunjuk oleh jalur ini. |
| [Dispose](../../aspose.gis/multistreampath/dispose/)() | Hancurkan objek dan isinya. |
| [GetExtension](../../aspose.gis/abstractpath/getextension/)() | Mengembalikan ekstensi dari [`AbstractPath`](../abstractpath/) ini. |
| [GetFileName](../../aspose.gis/abstractpath/getfilename/)() | Mengembalikan nama file dan ekstensi dari [`AbstractPath`](../abstractpath/) ini. |
| [GetFileNameWithoutExtension](../../aspose.gis/abstractpath/getfilenamewithoutextension/)() | Mengembalikan nama file dari [`AbstractPath`](../abstractpath/) ini tanpa ekstensi. |
| override [IsFile](../../aspose.gis/multistreampath/isfile/)() | Mendapatkan nilai yang menunjukkan apakah jalur ini menunjuk ke file yang ada dan dapat dibuka untuk membaca. |
| override [ListDirectory](../../aspose.gis/multistreampath/listdirectory/)() | Mengembalikan jalur yang berada di dalam `AbstractPath` ini, jika itu adalah direktori. |
| override [Open](../../aspose.gis/multistreampath/open/)(FileAccess) | Menyederhanakan sekumpulan format multi‑file streaming terbuka menjadi jalur untuk mengakses data. |
| virtual [WithExtension](../../aspose.gis/abstractpath/withextension/)(string) | Mengembalikan [`AbstractPath`](../abstractpath/) baru dengan ekstensi file diubah ke nilai yang ditentukan. |

### Lihat Juga

* class [AbstractPath](../abstractpath/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


