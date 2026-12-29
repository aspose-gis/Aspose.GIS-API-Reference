---
title: "Kelas LinearRing"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Geometries.LinearRing. LinearRing adalah LineString yang bersifat tertutup dan sederhana"
type: docs
weight: 2910
url: /id/net/aspose.gis.geometries/linearring/
---
## LinearRing class

Sebuah `LinearRing` adalah sebuah [`LineString`](../linestring/) yang bersifat tertutup dan sederhana.

```csharp
public class LinearRing : LineString, ILinearRing
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [LinearRing](linearring/#constructor)() | Menginisialisasi sebuah instance baru dari kelas `LinearRing`. |
| [LinearRing](linearring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | Menginisialisasi sebuah instance baru dari kelas `LinearRing`. |
| [LinearRing](linearring/#constructor_1)(ILineString) | Menginisialisasi sebuah instance baru dari kelas `LinearRing`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Mendapatkan jumlah dimensi koordinat untuk [`Geometry`](../geometry/) ini. |
| [Count](../../aspose.gis.geometries/linestring/count/) { get; } | Mendapatkan jumlah titik dalam [`LineString`](../linestring/). |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Mendapatkan dimensi topologis dari [`Geometry`](../geometry/) ini. |
| override [EndPoint](../../aspose.gis.geometries/linestring/endpoint/) { get; } | Mengembalikan salinan titik akhir kurva. |
| override [GeometryType](../../aspose.gis.geometries/linearring/geometrytype/) { get; } | Mendapatkan tipe geometri. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Mendapatkan nilai yang menunjukkan apakah geometri ini adalah atau mengandung geometri kurva (bukan linear). |
| [HasM](../../aspose.gis.geometries/linestring/hasm/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat M. |
| [HasZ](../../aspose.gis.geometries/linestring/hasz/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat Z. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Mendapatkan nilai yang menunjukkan apakah sebuah kurva tertutup. Sebuah kurva tertutup jika titik mulai sama dengan titik akhirnya. |
| override [IsEmpty](../../aspose.gis.geometries/linestring/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini kosong. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini sederhana dari sudut pandang SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini valid. |
| [Item](../../aspose.gis.geometries/linestring/item/) { get; set; } | Mendapatkan atau mengatur [`IPoint`](../ipoint/) pada indeks yang ditentukan. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/linestring/spatialreferencesystem/) { get; set; } | Mendapatkan SpatialReferenceSystem dari instance ini. Properti ini dapat bernilai `null`, jika SpatialReferenceSystem belum diatur. Menetapkan SpatialReferenceSystem baru tidak akan melakukan transformasi koordinat apa pun, hanya referensi yang akan berubah. |
| override [StartPoint](../../aspose.gis.geometries/linestring/startpoint/) { get; } | Mengembalikan salinan titik awal kurva. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(IPoint) | Menambahkan sebuah titik ke akhir garis. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double) | Menambahkan sebuah titik ke akhir garis. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double, double) | Menambahkan sebuah titik ke akhir garis. |
| [AddPoint](../../aspose.gis.geometries/linestring/addpoint/)(double, double, double, double) | Menambahkan sebuah titik ke akhir garis. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| override [Clone](../../aspose.gis.geometries/linearring/clone/)() | Mengkloning instance ini. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Menentukan apakah geometri ini menutupi geometri yang ditentukan. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan saling bersilangan. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Mengurangkan geometri yang ditentukan dari geometri ini. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Menentukan apakah geometri ini tidak berpotongan dengan geometri yang ditentukan. |
| [Equals](../../aspose.gis.geometries/linestring/equals/)(ILineString) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [Equals](../../aspose.gis.geometries/linestring/equals/)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Menghitung luas geometri ini. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Menghitung wilayah buffer di sekitar geometri ini. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Menghitung centroid geometri ini. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Menghitung convex hull geometri ini. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan. |
| [GetEnumerator](../../aspose.gis.geometries/linestring/getenumerator/)() | Mengembalikan enumerator yang mengiterasi koleksi. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Menghitung dan mengembalikan batas wilayah geometri ini. |
| override [GetHashCode](../../aspose.gis.geometries/linestring/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Menghitung panjang geometri ini. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Membangun irisan antara geometri ini dan geometri yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan. |
| [IsClockwise](../../aspose.gis.geometries/linearring/isclockwise/)() | Menentukan apakah cincin memiliki arah berputar searah jarum jam. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Menentukan apakah matriks irisan DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. |
| override [Reverse](../../aspose.gis.geometries/linestring/reverse/)() | Membalik urutan titik dalam [`LineString`](../linestring/) ini. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Membulatkan koordinat M ke jumlah digit pecahan yang ditentukan. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Membulatkan koordinat X dan Y ke jumlah digit pecahan yang ditentukan. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Membulatkan koordinat Z ke jumlah digit pecahan yang ditentukan. |
| override [SetEmpty](../../aspose.gis.geometries/linestring/setempty/)() | Membuat [`Geometry`](../geometry/) ini kosong. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Menentukan apakah geometri ini secara spasial berisi geometri yang ditentukan. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Membangun selisih simetris antara geometri ini dan geometri yang ditentukan. |
| [ToEditable](../../aspose.gis.geometries/linearring/toeditable/#toeditable_2)() | Mendapatkan salinan yang dapat diedit dari geometri ini. (4 metode) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default. (2 metode) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan. (2 metode) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Menerjemahkan geometri ini ke representasi Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Menggabungkan geometri ini dan geometri yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Menentukan apakah geometri ini berada dalam rentang yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Menentukan apakah geometri ini berada dalam geometri yang ditentukan. |

### Lihat Juga

* class [LineString](../linestring/)
* interface [ILinearRing](../ilinearring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


