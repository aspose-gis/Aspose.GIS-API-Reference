---
title: "GeoConvert.TryParsePointText"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeoConvert. Mengonversi string yang berisi koordinat menjadi objek IPoint. Nilai kembali menunjukkan apakah konversi berhasil atau gagal."
type: docs
weight: 30
url: /id/net/aspose.gis/geoconvert/tryparsepointtext/
---
## GeoConvert.TryParsePointText method

Mengonversi string yang berisi koordinat menjadi objek IPoint. Nilai kembali menunjukkan apakah konversi berhasil atau gagal.

```csharp
public static bool TryParsePointText(string text, out IPoint point)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| teks | String | String yang berisi koordinat untuk dikonversi. String harus berisi baik koordinat lintang maupun bujur. Koordinat harus dipisahkan oleh spasi, koma, atau titik koma. |
| IPoint | IPoint& | Saat metode ini mengembalikan, berisi objek IPoint dengan koordinat yang telah diurai, jika konversi berhasil, atau null jika konversi gagal. |

### Nilai Kembali

True jika teks berhasil diurai, jika tidak False.

## Catatan

Contoh: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Lihat Juga

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


