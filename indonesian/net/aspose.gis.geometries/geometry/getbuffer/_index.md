---
title: "Geometry.GetBuffer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menghitung wilayah buffer di sekitar geometri ini"
type: docs
weight: 210
url: /id/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Menghitung wilayah buffer di sekitar geometri ini.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| jarak | Double | Lebar wilayah buffer. |
| quadrantSegments | Int32 | Jumlah segmen yang digunakan untuk mendekati kelengkungan 90 derajat. Semakin besar angka ini, semakin baik pendekatan kurva yang dihasilkan. Nilai default adalah 30. |

### Nilai Kembali

Geometri yang mewakili semua titik yang berada dalam jarak tertentu dari geometri ini. Jenis hasilnya dapat berupa [`Null`](../null/), [`IPolygon`](../../ipolygon/) atau [`IMultiPolygon`](../../imultipolygon/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentOutOfRangeException | Segmen kuadran kurang dari atau sama dengan 0. |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


