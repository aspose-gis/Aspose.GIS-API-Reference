---
title: "IGeometry.GetBuffer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menghitung wilayah buffer di sekitar geometri ini"
type: docs
weight: 200
url: /id/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Menghitung wilayah buffer di sekitar geometri ini.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jarak | Double | Lebar wilayah buffer (dalam satuan Referensi Spasial). |
| quadrantSegments | Int32 | Jumlah segmen yang digunakan untuk mendekati kelengkungan 90 derajat. Semakin besar angka ini, semakin baik pendekatan kurva yang dihasilkan. Nilai default adalah 30. |

### Nilai Kembali

Geometri yang merepresentasikan semua titik yang berada dalam jarak tertentu dari geometri ini. Tipe hasilnya berupa [`Null`](../../geometry/null/), [`IPolygon`](../../ipolygon/) atau [`IMultiPolygon`](../../imultipolygon/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentOutOfRangeException | Segmen kuadran kurang dari atau sama dengan 0. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


