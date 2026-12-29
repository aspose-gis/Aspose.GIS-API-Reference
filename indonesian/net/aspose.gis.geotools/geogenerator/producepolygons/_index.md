---
title: "GeoGenerator.ProducePolygons"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeoGenerator. Membuat Enumerator IPolygon baru dengan sejumlah item acak yang semuanya berada dalam suatu extent yang diberikan."
type: docs
weight: 30
url: /id/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Membuat Enumerator IPolygon baru dengan sejumlah item acak yang diberikan, semuanya berada dalam jangkauan yang ditentukan.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| rect | Extent | Area yang ditentukan (lihat [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Opsi pembuatan poligon (lihat [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Nilai Kembali

Array poligon (lihat enumerasi [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah poligon harus lebih besar dari satu. |
| NullReferenceException | Extent harus memiliki nilai (tidak boleh NULL) |
| ArgumentException | Panjang minimum dan maksimum harus tidak sama dan lebih besar dari 0 |
| ArgumentException | Panjang maksimum harus lebih besar dari minimum |

### Lihat Juga

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


