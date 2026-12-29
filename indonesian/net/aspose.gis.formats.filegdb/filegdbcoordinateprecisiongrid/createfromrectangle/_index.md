---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FileGdbCoordinatePrecisionGrid. Membuat FileGdbCoordinatePrecisionGrid baru sehingga semua nilai dalam sebuah persegi panjang dapat direpresentasikan"
type: docs
weight: 20
url: /id/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Membuat `FileGdbCoordinatePrecisionGrid` baru sehingga semua nilai dalam sebuah persegi panjang dapat direpresentasikan.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| p1 | Titik yang akan ditambahkan. | Salah satu sudut persegi panjang. |
| p2 | Titik yang akan ditambahkan. | Sudut berlawanan dari persegi panjang. Harus memiliki dimensi yang sama dengan *p1*. |

### Nilai Kembali

`FileGdbCoordinatePrecisionGrid` sehingga semua nilai dalam sebuah persegi panjang dapat direpresentasikan. Nilai di luar persegi panjang tidak dapat direpresentasikan, sehingga semua koordinat yang akan ditulis ke lapisan FileGDB harus berada di dalam persegi panjang.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | *p1* dan *p2* tidak membentuk persegi panjang valid yang tidak kosong: *p1* atau *p2* kosong. Flag 'HasZ' pada *p1* tidak sama dengan flag 'HasZ' pada *p2* Flag 'HasM' pada *p1* tidak sama dengan flag 'HasM' pada *p2* Koordinat 'X' pada *p1* sama dengan koordinat 'X' pada *p2* Koordinat 'Y' pada *p1* sama dengan koordinat 'Y' pada *p2* Koordinat 'Z' pada *p1* sama dengan koordinat 'Z' pada *p2* Koordinat 'M' pada *p1* sama dengan koordinat 'M' pada *p2* Setiap koordinat bernilai NaN atau tak terhingga. |

### Lihat Juga

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


