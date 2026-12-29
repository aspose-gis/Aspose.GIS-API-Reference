---
title: "Kelas Polygon"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Geometries.Polygon. Sebuah Polygon adalah permukaan planar yang didefinisikan oleh 1 batas luar dan 0 atau lebih batas dalam."
type: docs
weight: 2980
url: /id/net/aspose.gis.geometries/polygon/
---
## Polygon class

`Polygon` adalah permukaan planar, yang didefinisikan oleh 1 batas luar dan 0 atau lebih batas dalam.

```csharp
public class Polygon : Surface, IPolygon
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Polygon](polygon/#constructor)() | Menginisialisasi sebuah instance baru dari kelas `Polygon`. |
| [Polygon](polygon/#constructor_1)(ILinearRing) | Menginisialisasi sebuah instance baru dari kelas `Polygon`. |
| [Polygon](polygon/#constructor_2)(ILinearRing, IEnumerable&lt;ILinearRing&gt;) | Menginisialisasi sebuah instance baru dari kelas `Polygon`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Mendapatkan jumlah dimensi koordinat untuk [`Geometry`](../geometry/) ini. |
| [Dimension](../../aspose.gis.geometries/surface/dimension/) { get; } | Mendapatkan dimensi topologis dari [`Geometry`](../geometry/) ini. |
| [ExteriorRing](../../aspose.gis.geometries/polygon/exteriorring/) { get; set; } | Mendapatkan cincin luar. |
| override [GeometryType](../../aspose.gis.geometries/polygon/geometrytype/) { get; } | Mendapatkan tipe geometri. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Mendapatkan nilai yang menunjukkan apakah geometri ini adalah atau mengandung geometri kurva (bukan linear). |
| override [HasM](../../aspose.gis.geometries/polygon/hasm/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat M. |
| override [HasZ](../../aspose.gis.geometries/polygon/hasz/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat Z. |
| [InteriorRingsCount](../../aspose.gis.geometries/polygon/interiorringscount/) { get; } | Mendapatkan jumlah cincin dalam. |
| override [IsEmpty](../../aspose.gis.geometries/polygon/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini kosong. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini sederhana dari sudut pandang SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini valid. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/polygon/spatialreferencesystem/) { get; set; } | Mendapatkan SpatialReferenceSystem dari instance ini. Properti ini dapat bernilai `null`, jika SpatialReferenceSystem tidak diketahui. Menetapkan SpatialReferenceSystem baru tidak akan melakukan transformasi koordinat apa pun, hanya referensi yang akan berubah. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddInteriorRing](../../aspose.gis.geometries/polygon/addinteriorring/)(ILinearRing) | Menambahkan cincin dalam. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| override [Clone](../../aspose.gis.geometries/polygon/clone/)() | Mengkloning instance ini. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Menentukan apakah geometri ini menutupi geometri yang ditentukan. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan saling bersilangan. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Mengurangkan geometri yang ditentukan dari geometri ini. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Menentukan apakah geometri ini tidak berpotongan dengan geometri yang ditentukan. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals)(ICurvePolygon) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals_1)(IPolygon) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| override [Equals](../../aspose.gis.geometries/polygon/equals/#equals_2)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Menghitung luas geometri ini. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Menghitung wilayah buffer di sekitar geometri ini. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Menghitung centroid geometri ini. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Menghitung convex hull geometri ini. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Menghitung dan mengembalikan batas wilayah geometri ini. |
| override [GetHashCode](../../aspose.gis.geometries/polygon/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [GetInteriorRing](../../aspose.gis.geometries/polygon/getinteriorring/)(int) | Mendapatkan cincin dalam berdasarkan indeksnya. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Menghitung panjang geometri ini. |
| override [GetPointOnSurface](../../aspose.gis.geometries/polygon/getpointonsurface/)() | Menemukan titik yang dijamin berada pada polygon ini. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Membangun irisan antara geometri ini dan geometri yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Menentukan apakah matriks irisan DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Membulatkan koordinat M ke jumlah digit pecahan yang ditentukan. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Membulatkan koordinat X dan Y ke jumlah digit pecahan yang ditentukan. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Membulatkan koordinat Z ke jumlah digit pecahan yang ditentukan. |
| override [SetEmpty](../../aspose.gis.geometries/polygon/setempty/)() | Membuat [`Geometry`](../geometry/) ini kosong. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Menentukan apakah geometri ini secara spasial berisi geometri yang ditentukan. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Membangun selisih simetris antara geometri ini dan geometri yang ditentukan. |
| [ToEditable](../../aspose.gis.geometries/polygon/toeditable/#toeditable_1)() | Mendapatkan salinan yang dapat diedit dari geometri ini. (3 metode) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)() | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default. (2 metode) |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)(double) | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan. (2 metode) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Menerjemahkan geometri ini ke representasi Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Menggabungkan geometri ini dan geometri yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Menentukan apakah geometri ini berada dalam rentang yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Menentukan apakah geometri ini berada dalam geometri yang ditentukan. |
| [operator ==](../../aspose.gis.geometries/polygon/op_equality/) | Mengimplementasikan operator ==. |
| [operator !=](../../aspose.gis.geometries/polygon/op_inequality/) | Mengimplementasikan operator !=. |

### Lihat Juga

* class [Surface](../surface/)
* interface [IPolygon](../ipolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


