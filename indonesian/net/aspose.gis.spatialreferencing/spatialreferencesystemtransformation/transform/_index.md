---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode SpatialReferenceSystemTransformation. Mengubah geometri dari sistem referensi spasial sumber ke sistem referensi spasial target"
type: docs
weight: 40
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Mengubah geometri dari sistem referensi spasial sumber ke sistem referensi spasial target.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| geometri | IGeometry | Geometri yang akan diubah. |

### Nilai Kembali

Geometri baru dalam sistem referensi spasial target.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Geometri adalah `null`. |
| ArgumentException | Geometri [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) tidak `null` dan tidak setara dengan [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Transformasi gagal. |

### Lihat Juga

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


