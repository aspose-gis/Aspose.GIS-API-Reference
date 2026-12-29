---
title: "GeoConvert.ParsePointText"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeoConvert. Mengonversi string yang berisi koordinat menjadi objek IPoint"
type: docs
weight: 20
url: /id/net/aspose.gis/geoconvert/parsepointtext/
---
## GeoConvert.ParsePointText method

Mengonversi string yang berisi koordinat menjadi objek IPoint.

```csharp
public static IPoint ParsePointText(string text)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| teks | String | String yang berisi koordinat untuk dikonversi. String harus berisi baik koordinat lintang maupun bujur. Koordinat harus dipisahkan oleh spasi, koma, atau titik koma. |

### Nilai Kembali

Objek IPoint dengan koordinat yang setara dengan string masukan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| [GisException](../../gisexception/) |  |

## Catatan

Contoh: "80° 151°", "74°50.82', 172°08.21'", "80°;151°", "2CMB", "2CMB6682893142", "2C MB 66828 93142", "WMAQ12405535".

### Lihat Juga

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [GeoConvert](../)
* namespace [Aspose.Gis](../../geoconvert/)
* assembly [Aspose.GIS](../../../)


