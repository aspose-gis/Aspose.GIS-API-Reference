---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode SpatialReferenceSystem. Membuat transformasi dari SpatialReferenceSystem ini ke SpatialReferenceSystem lain"
type: docs
weight: 180
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | `SpatialReferenceSystem` lain. |

### Nilai Kembali

Transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| NotSupportedException | Transformasi antara `SpatialReferenceSystem` ini dan argumen tidak didukung. Hal ini dapat terjadi karena salah satu proyeksi tidak didukung, atau salah satu sistem adalah [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) atau [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | Transformasi gagal dibuat karena parameter yang salah di dalam `SpatialReferenceSystem`. |

### Lihat Juga

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


