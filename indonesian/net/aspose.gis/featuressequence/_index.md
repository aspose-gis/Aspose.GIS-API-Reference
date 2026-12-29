---
title: "Kelas FeaturesSequence"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.FeaturesSequence. FeaturesSequence mewakili sekumpulan fitur vektor"
type: docs
weight: 1660
url: /id/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` mewakili sekumpulan fitur vektor.

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | Mendapatkan koleksi atribut khusus untuk fitur dalam [`VectorLayer`](../vectorlayer/). |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Mendapatkan sistem referensi spasial dari urutan fitur ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Mengembalikan enumerator yang mengiterasi koleksi. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Mendapatkan batas spasial lapisan ini. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | Menyimpan urutan fitur ke lapisan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | Menyimpan urutan fitur ke lapisan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | Menyimpan urutan fitur ke lapisan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | Menyimpan urutan fitur ke lapisan. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Membagi fitur berdasarkan tipe geometri. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Memilih fitur dengan nilai atribut yang sama dengan nilai yang diberikan. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Memilih fitur dengan nilai atribut lebih besar dari nilai yang diberikan. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Memilih fitur dengan nilai atribut lebih besar atau sama dengan nilai yang diberikan. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | Menyaring fitur berdasarkan ekstensi. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | Menyaring fitur berdasarkan gabungan semua geometri dalam urutan fitur lain. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | Menyaring fitur berdasarkan geometri yang diberikan. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Menggabungkan kriteria seleksi menjadi satu kueri menggunakan linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Memilih fitur dengan nilai atribut tidak sama dengan nilai yang diberikan. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Memilih fitur dengan atribut tidak sama dengan null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Memilih fitur dengan atribut sama dengan null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Memilih fitur dengan atribut yang disetel. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Memilih fitur dengan nilai atribut lebih kecil dari nilai yang diberikan. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Memilih fitur dengan nilai atribut lebih kecil atau sama dengan nilai yang diberikan. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Memilih fitur dimana atribut yang ditentukan tidak disetel. |

### Lihat Juga

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


