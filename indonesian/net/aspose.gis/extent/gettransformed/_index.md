---
title: "Extent.GetTransformed"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Extent. Mengembalikan extent baru dalam SpatialReferenceSystem yang ditentukan yang mencakup extent ini."
type: docs
weight: 150
url: /id/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Mengembalikan extent baru dalam [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) yang ditentukan yang mencakup extent ini.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) untuk ditransformasi ke. |

### Nilai Kembali

Hasil transformasi extent ini ke SRS yang ditentukan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| NotSupportedException | Transformasi ke SRS yang diberikan tidak didukung. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformasi gagal. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari ekstensi ini adalah `null`. |

### Lihat Juga

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


