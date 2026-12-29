---
title: "Kelas CompoundCurve"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Geometries.CompoundCurve. Sebuah kurva yang mewakili urutan kurva bersebelahan sehingga kurva yang berdekatan bergabung pada titik akhir mereka"
type: docs
weight: 2670
url: /id/net/aspose.gis.geometries/compoundcurve/
---
## CompoundCurve class

Kurva yang mewakili urutan kurva bersebelahan sehingga kurva yang berdekatan bergabung pada titik akhir mereka.

```csharp
public class CompoundCurve : Curve, ICompoundCurve
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [CompoundCurve](compoundcurve/#constructor)() | Menginisialisasi instance baru dari kelas `CompoundCurve`. |
| [CompoundCurve](compoundcurve/#constructor_1)(ICompoundCurve) | Menginisialisasi instance baru dari kelas `CompoundCurve`. |
| [CompoundCurve](compoundcurve/#constructor_2)(IEnumerable&lt;ICurve&gt;) | Menginisialisasi instance baru dari kelas `CompoundCurve`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Mendapatkan jumlah dimensi koordinat untuk [`Geometry`](../geometry/) ini. |
| [Count](../../aspose.gis.geometries/compoundcurve/count/) { get; } | Mendapatkan jumlah kurva dalam [`ICompoundCurve`](../icompoundcurve/). |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Mendapatkan dimensi topologis dari [`Geometry`](../geometry/) ini. |
| override [EndPoint](../../aspose.gis.geometries/compoundcurve/endpoint/) { get; } | Mengembalikan salinan titik akhir kurva. |
| override [GeometryType](../../aspose.gis.geometries/compoundcurve/geometrytype/) { get; } | Mendapatkan tipe geometri. |
| override [HasCurveGeometry](../../aspose.gis.geometries/compoundcurve/hascurvegeometry/) { get; } | Mendapatkan nilai yang menunjukkan apakah geometri ini adalah atau mengandung geometri kurva (bukan linear). |
| [HasM](../../aspose.gis.geometries/compoundcurve/hasm/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat M. |
| [HasZ](../../aspose.gis.geometries/compoundcurve/hasz/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat Z. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Mendapatkan nilai yang menunjukkan apakah sebuah kurva tertutup. Sebuah kurva tertutup jika titik mulai sama dengan titik akhirnya. |
| override [IsEmpty](../../aspose.gis.geometries/compoundcurve/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini kosong. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini sederhana dari sudut pandang SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini valid. |
| [Item](../../aspose.gis.geometries/compoundcurve/item/) { get; } | Mendapatkan [`ICurve`](../icurve/) pada indeks yang ditentukan. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/compoundcurve/spatialreferencesystem/) { get; set; } | Mendapatkan SpatialReferenceSystem dari instance ini. Properti ini dapat bernilai `null`, jika SpatialReferenceSystem belum diatur. Menetapkan SpatialReferenceSystem baru tidak akan melakukan transformasi koordinat apa pun, hanya referensi yang akan berubah. |
| override [StartPoint](../../aspose.gis.geometries/compoundcurve/startpoint/) { get; } | Mengembalikan salinan titik awal kurva. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddCurve](../../aspose.gis.geometries/compoundcurve/addcurve/)(ICurve) | Menambahkan sebuah kurva ke akhir `CompoundCurve` ini. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| override [Clone](../../aspose.gis.geometries/compoundcurve/clone/)() | Mengkloning instance ini. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Menentukan apakah geometri ini menutupi geometri yang ditentukan. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan saling bersilangan. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Mengurangkan geometri yang ditentukan dari geometri ini. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Menentukan apakah geometri ini tidak berpotongan dengan geometri yang ditentukan. |
| [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals)(ICompoundCurve) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [Equals](../../aspose.gis.geometries/compoundcurve/equals/#equals_1)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Menghitung luas geometri ini. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Menghitung wilayah buffer di sekitar geometri ini. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Menghitung centroid geometri ini. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Menghitung convex hull geometri ini. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan. |
| [GetEnumerator](../../aspose.gis.geometries/compoundcurve/getenumerator/)() | Mengembalikan enumerator yang mengiterasi koleksi. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Menghitung dan mengembalikan batas wilayah geometri ini. |
| override [GetHashCode](../../aspose.gis.geometries/compoundcurve/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Menghitung panjang geometri ini. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Membangun irisan antara geometri ini dan geometri yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Menentukan apakah matriks irisan DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. |
| override [Reverse](../../aspose.gis.geometries/compoundcurve/reverse/)() | Membalikkan `CompoundCurve` ini. Artinya - membalik urutan kurva dan setiap kurva di dalam kurva gabungan ini. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Membulatkan koordinat M ke jumlah digit pecahan yang ditentukan. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Membulatkan koordinat X dan Y ke jumlah digit pecahan yang ditentukan. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Membulatkan koordinat Z ke jumlah digit pecahan yang ditentukan. |
| override [SetEmpty](../../aspose.gis.geometries/compoundcurve/setempty/)() | Membuat [`Geometry`](../geometry/) ini kosong. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Menentukan apakah geometri ini secara spasial berisi geometri yang ditentukan. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Membangun selisih simetris antara geometri ini dan geometri yang ditentukan. |
| [ToEditable](../../aspose.gis.geometries/compoundcurve/toeditable/#toeditable)() | Mendapatkan salinan yang dapat diedit dari geometri ini. (3 metode) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default. (2 metode) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan. (2 metode) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Menerjemahkan geometri ini ke representasi Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Menggabungkan geometri ini dan geometri yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Menentukan apakah geometri ini berada dalam rentang yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Menentukan apakah geometri ini berada dalam geometri yang ditentukan. |
| [operator ==](../../aspose.gis.geometries/compoundcurve/op_equality/) | Mengimplementasikan operator ==. |
| [operator !=](../../aspose.gis.geometries/compoundcurve/op_inequality/) | Mengimplementasikan operator !=. |

## Catatan

Kurva gabungan tidak dapat berisi kurva gabungan lainnya.

### Lihat Juga

* class [Curve](../curve/)
* interface [ICompoundCurve](../icompoundcurve/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


