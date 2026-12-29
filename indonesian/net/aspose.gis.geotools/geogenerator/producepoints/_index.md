---
title: "GeoGenerator.ProducePoints"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeoGenerator. Membuat sebuah array titik yang termasuk dalam area yang ditentukan"
type: docs
weight: 20
url: /id/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Membuat array titik yang termasuk dalam area yang ditentukan.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| rect | Extent | Area yang ditentukan (lihat [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Opsi pembuatan titik (lihat [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Nilai Kembali

Array titik (lihat enumerasi [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah titik harus lebih besar dari satu. |
| NullReferenceException | Extent harus memiliki nilai (tidak boleh NULL). |

### Lihat Juga

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


