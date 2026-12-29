---
title: "GeoGenerator.ProduceStars"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeoGenerator. Membuat sebuah array bintang, semuanya berada dalam rentang yang diberikan"
type: docs
weight: 40
url: /id/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Membuat array bintang, semuanya berada dalam jangkauan yang ditentukan.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| rect | Extent | Area yang ditentukan (lihat [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Opsi pembuatan poligon (lihat [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Nilai Kembali

Array bintang (lihat enumerasi [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah bintang harus lebih besar dari satu. |
| NullReferenceException | Extent harus memiliki nilai (tidak boleh NULL) |
| ArgumentException | Panjang minimum dan maksimum harus tidak sama dan lebih besar dari 3 |
| ArgumentException | Panjang maksimum harus lebih besar dari minimum |

### Lihat Juga

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


