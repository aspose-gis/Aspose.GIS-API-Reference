---
title: "Kelas VectorLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.VectorLayer. Mewakili lapisan vektor. Lapisan vektor adalah kumpulan fitur geografis yang disimpan dalam sebuah file."
type: docs
weight: 5050
url: /id/net/aspose.gis/vectorlayer/
---
## VectorLayer class

Mewakili lapisan vektor. Lapisan vektor adalah kumpulan fitur geografis, disimpan dalam sebuah file.

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | Mendapatkan koleksi atribut khusus untuk fitur dalam `VectorLayer` ini. |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | Mendapatkan jumlah fitur dalam lapisan ini. |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | Mendapatkan [`Driver`](./driver/) yang menginstansiasi lapisan ini. |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | Mendapatkan tipe geometri untuk lapisan. |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | Mendapatkan [`Feature`](../feature/) pada indeks yang ditentukan. |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | Mendapatkan sistem referensi spasial dari urutan fitur ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | Membuat lapisan dan membukanya untuk menambahkan fitur baru. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | Membuat lapisan dan membukanya untuk menambahkan. |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | Buka lapisan untuk membaca. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | Buka lapisan untuk membaca. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | Buka lapisan untuk membaca. |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | Buka lapisan untuk membaca. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | Menambahkan fitur baru ke lapisan, jika didukung oleh [`Driver`](./driver/) milik `VectorLayer`. |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | Menambahkan fitur baru dengan gaya yang ditentukan ke lapisan, jika didukung oleh [`Driver`](./driver/) milik `VectorLayer`. |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | Buat klon lapisan sebagai format InMemory. |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | Membuat (tetapi tidak menambahkan ke lapisan) sebuah fitur baru dengan atribut yang cocok dengan koleksi atribut lapisan ini. Setelah selesai mengatur data untuk fitur, gunakan [`Add`](./add/) untuk menambahkan fitur ke lapisan. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | Menyalin atribut `VectorLayer` lain ke yang ini. |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | Menyalin atribut `VectorLayer` lain ke yang ini. |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | Melepaskan sumber daya yang digunakan oleh `VectorLayer`. |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | Mencari indeks [`Feature`](../feature/) berdasarkan kondisi. |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | Mengembalikan enumerator yang mengiterasi koleksi. |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | Mendapatkan batas spasial lapisan ini. |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | Menggabungkan lapisan ke lapisan saat ini. |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | Menggabungkan lapisan ke lapisan saat ini berdasarkan geometri. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | Mendapatkan fitur terdekat ke titik yang diberikan. |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | Mendapatkan fitur terdekat ke koordinat yang diberikan. |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | Hapus [`Feature`](../feature/) pada indeks yang ditentukan. |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | Ganti [`Feature`](../feature/) pada indeks yang ditentukan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | Menyimpan urutan fitur ke lapisan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | Menyimpan urutan fitur ke lapisan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | Menyimpan urutan fitur ke lapisan. |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | Menyimpan urutan fitur ke lapisan. |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | Membagi fitur berdasarkan tipe geometri. |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | Memuat indeks atribut untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereGreater`](../featuressequence/wheregreater/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks. |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | Memuat indeks atribut untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereGreater`](../featuressequence/wheregreater/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks. |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | Memuat indeks spasial untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereIntersects`](../featuressequence/whereintersects/) dan [`NearestTo`](./nearestto/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks. |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | Memuat indeks spasial untuk mempercepat penyaringan berdasarkan nilai atribut dalam metode filter seperti [`WhereIntersects`](../featuressequence/whereintersects/) dan [`NearestTo`](./nearestto/). Jika indeks tidak ada, buat terlebih dahulu. Gunakan *forceRebuild* untuk memaksa pembuatan ulang indeks. |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | Memilih fitur dengan nilai atribut yang sama dengan nilai yang diberikan. |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | Memilih fitur dengan nilai atribut lebih besar dari nilai yang diberikan. |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | Memilih fitur dengan nilai atribut lebih besar atau sama dengan nilai yang diberikan. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | Menyaring fitur berdasarkan ekstensi. |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | Menyaring fitur berdasarkan gabungan semua geometri dalam urutan fitur lain. |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | Menyaring fitur berdasarkan geometri yang diberikan. |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | Menggabungkan kriteria seleksi menjadi satu kueri menggunakan linq. |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | Memilih fitur dengan nilai atribut tidak sama dengan nilai yang diberikan. |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | Memilih fitur dengan atribut tidak sama dengan null. |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | Memilih fitur dengan atribut sama dengan null. |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | Memilih fitur dengan atribut yang disetel. |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | Memilih fitur dengan nilai atribut lebih kecil dari nilai yang diberikan. |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | Memilih fitur dengan nilai atribut lebih kecil atau sama dengan nilai yang diberikan. |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | Memilih fitur dimana atribut yang ditentukan tidak disetel. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | Mengonversi lapisan ke format yang berbeda. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | Mengonversi lapisan ke format yang berbeda. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | Mengonversi lapisan ke format yang berbeda. |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | Mengonversi lapisan ke format yang berbeda. |

### Lihat Juga

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


