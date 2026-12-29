---
title: "Kelas GeometryCollection"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Geometries.GeometryCollection. GeometryCollection adalah sebuah Geometry yang merupakan kumpulan satu atau lebih geometri."
type: docs
weight: 2710
url: /id/net/aspose.gis.geometries/geometrycollection/
---
## GeometryCollection class

`GeometryCollection` adalah sebuah [`Geometry`](../geometry/) yang merupakan kumpulan satu atau lebih geometri.

```csharp
public class GeometryCollection : Geometry, IGeometryCollection
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [GeometryCollection](geometrycollection/)() | Menginisialisasi sebuah instance baru dari kelas `GeometryCollection`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Mendapatkan jumlah dimensi koordinat untuk [`Geometry`](../geometry/) ini. |
| [Count](../../aspose.gis.geometries/geometrycollection/count/) { get; } | Mendapatkan jumlah geometri dalam koleksi ini. |
| override [Dimension](../../aspose.gis.geometries/geometrycollection/dimension/) { get; } | Mendapatkan dimensi topologis dari [`Geometry`](../geometry/) ini. Jika koleksi kosong, Point dikembalikan. |
| override [GeometryType](../../aspose.gis.geometries/geometrycollection/geometrytype/) { get; } | Mendapatkan tipe geometri. |
| override [HasCurveGeometry](../../aspose.gis.geometries/geometrycollection/hascurvegeometry/) { get; } | Mendapatkan nilai yang menunjukkan apakah geometri ini adalah atau mengandung geometri kurva (bukan linear). |
| override [HasM](../../aspose.gis.geometries/geometrycollection/hasm/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat M. |
| override [HasZ](../../aspose.gis.geometries/geometrycollection/hasz/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat Z. |
| override [IsEmpty](../../aspose.gis.geometries/geometrycollection/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini kosong. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini sederhana dari sudut pandang SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini valid. |
| [Item](../../aspose.gis.geometries/geometrycollection/item/) { get; } | Mendapatkan sebuah [`IGeometry`](../igeometry/) pada indeks yang ditentukan. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/geometrycollection/spatialreferencesystem/) { get; set; } | Mendapatkan SpatialReferenceSystem dari instance ini. Properti ini dapat bernilai `null`, jika SpatialReferenceSystem tidak diketahui. Menetapkan SpatialReferenceSystem baru tidak akan melakukan transformasi koordinat apa pun, hanya referensi yang akan berubah. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Add](../../aspose.gis.geometries/geometrycollection/add/)(IGeometry) | Menambahkan geometri yang ditentukan ke dalam koleksi. |
| [AddRange](../../aspose.gis.geometries/geometrycollection/addrange/)(IEnumerable&lt;IGeometry&gt;) | Menambahkan geometri-geometri yang ditentukan ke dalam koleksi. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| override [Clone](../../aspose.gis.geometries/geometrycollection/clone/)() | Mengkloning instance ini. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Menentukan apakah geometri ini menutupi geometri yang ditentukan. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan saling bersilangan. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Mengurangkan geometri yang ditentukan dari geometri ini. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Menentukan apakah geometri ini tidak berpotongan dengan geometri yang ditentukan. |
| [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals)(IGeometryCollection) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [Equals](../../aspose.gis.geometries/geometrycollection/equals/#equals_1)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Menghitung luas geometri ini. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Menghitung wilayah buffer di sekitar geometri ini. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Menghitung centroid geometri ini. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Menghitung convex hull geometri ini. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan. |
| [GetEnumerator](../../aspose.gis.geometries/geometrycollection/getenumerator/)() | Mengembalikan enumerator yang mengiterasi koleksi. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Menghitung dan mengembalikan batas wilayah geometri ini. |
| override [GetHashCode](../../aspose.gis.geometries/geometrycollection/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Menghitung panjang geometri ini. |
| [GetPointOnSurface](../../aspose.gis.geometries/geometrycollection/getpointonsurface/)() | Menemukan titik yang dijamin berada pada salah satu permukaan dalam koleksi ini. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Membangun irisan antara geometri ini dan geometri yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Menentukan apakah matriks irisan DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan. |
| [RemoveAt](../../aspose.gis.geometries/geometrycollection/removeat/)(int) | Menghapus geometri yang ditentukan dari koleksi. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometrycollection/replacepolygonsbylines/#replacepolygonsbylines_1)() | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. (2 metode) |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Membulatkan koordinat M ke jumlah digit pecahan yang ditentukan. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Membulatkan koordinat X dan Y ke jumlah digit pecahan yang ditentukan. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Membulatkan koordinat Z ke jumlah digit pecahan yang ditentukan. |
| override [SetEmpty](../../aspose.gis.geometries/geometrycollection/setempty/)() | Membuat [`Geometry`](../geometry/) ini kosong. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Menentukan apakah geometri ini secara spasial berisi geometri yang ditentukan. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Membangun selisih simetris antara geometri ini dan geometri yang ditentukan. |
| [ToEditable](../../aspose.gis.geometries/geometrycollection/toeditable/#toeditable_1)() | Mendapatkan salinan yang dapat diedit dari geometri ini. (2 metode) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_2)() | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default. (2 metode) |
| [ToLinearGeometry](../../aspose.gis.geometries/geometrycollection/tolineargeometry/#tolineargeometry_3)(double) | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan. (2 metode) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Menerjemahkan geometri ini ke representasi Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Menggabungkan geometri ini dan geometri yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Menentukan apakah geometri ini berada dalam rentang yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Menentukan apakah geometri ini berada dalam geometri yang ditentukan. |
| [operator ==](../../aspose.gis.geometries/geometrycollection/op_equality/) | Mengimplementasikan operator ==. |
| [operator !=](../../aspose.gis.geometries/geometrycollection/op_inequality/) | Mengimplementasikan operator !=. |

### Lihat Juga

* class [Geometry](../geometry/)
* interface [IGeometryCollection](../igeometrycollection/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


