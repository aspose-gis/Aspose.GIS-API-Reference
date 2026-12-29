---
title: "GeoGenerator.ProduceLines"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeoGenerator. Membuat Enumerator ILineString baru dengan sejumlah item acak yang semuanya berada dalam suatu extent yang diberikan"
type: docs
weight: 10
url: /id/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Membuat Enumerator ILineString baru dengan sejumlah item acak yang diberikan, semuanya berada dalam jangkauan yang ditentukan.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| rect | Extent | Area yang ditentukan (lihat [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Opsi pembuatan garis (lihat [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Nilai Kembali

Array garis (lihat enumerasi [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah garis harus lebih besar dari satu. |
| NullReferenceException | Extent harus memiliki nilai (tidak boleh NULL) |

### Lihat Juga

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


