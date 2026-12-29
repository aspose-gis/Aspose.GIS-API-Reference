---
title: "Kelas CurvePolygon"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Geometries.CurvePolygon. Sebuah permukaan planar yang didefinisikan oleh 1 batas luar dan 0 atau lebih batas dalam"
type: docs
weight: 2690
url: /id/net/aspose.gis.geometries/curvepolygon/
---
## CurvePolygon class

Permukaan planar, didefinisikan oleh 1 batas luar dan 0 atau lebih batas dalam.

```csharp
public class CurvePolygon : Surface, ICurvePolygon
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [CurvePolygon](curvepolygon/#constructor)() | Menginisialisasi sebuah instance baru dari kelas `CurvePolygon`. |
| [CurvePolygon](curvepolygon/#constructor_1)(ICurve) | Menginisialisasi sebuah instance baru dari kelas `CurvePolygon`. |
| [CurvePolygon](curvepolygon/#constructor_2)(ICurve, IEnumerable&lt;ICurve&gt;) | Menginisialisasi sebuah instance baru dari kelas `CurvePolygon`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Mendapatkan jumlah dimensi koordinat untuk [`Geometry`](../geometry/) ini. |
| [Dimension](../../aspose.gis.geometries/surface/dimension/) { get; } | Mendapatkan dimensi topologis dari [`Geometry`](../geometry/) ini. |
| [ExteriorRing](../../aspose.gis.geometries/curvepolygon/exteriorring/) { get; set; } | Mendapatkan cincin luar. |
| override [GeometryType](../../aspose.gis.geometries/curvepolygon/geometrytype/) { get; } | Mendapatkan tipe geometri. |
| override [HasCurveGeometry](../../aspose.gis.geometries/curvepolygon/hascurvegeometry/) { get; } | Mendapatkan nilai yang menunjukkan apakah geometri ini adalah atau mengandung geometri kurva (bukan linear). |
| [HasM](../../aspose.gis.geometries/curvepolygon/hasm/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat M. |
| [HasZ](../../aspose.gis.geometries/curvepolygon/hasz/) { get; set; } | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki koordinat Z. |
| [InteriorRingsCount](../../aspose.gis.geometries/curvepolygon/interiorringscount/) { get; } | Mendapatkan jumlah cincin dalam. |
| override [IsEmpty](../../aspose.gis.geometries/curvepolygon/isempty/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini kosong. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini sederhana dari sudut pandang SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Mendapatkan nilai yang menunjukkan apakah instance ini valid. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/curvepolygon/spatialreferencesystem/) { get; set; } | Mendapatkan SpatialReferenceSystem dari instance ini. Properti ini dapat bernilai `null`, jika SpatialReferenceSystem tidak diketahui. Menetapkan SpatialReferenceSystem baru tidak akan melakukan transformasi koordinat apa pun, hanya referensi yang akan berubah. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AddInteriorRing](../../aspose.gis.geometries/curvepolygon/addinteriorring/)(ICurve) | Menambahkan cincin dalam. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Menerjemahkan geometri ini ke representasi Well-Known Binary-nya. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Mengekspor geometri ini ke representasi gambar. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Menerjemahkan geometri ini ke representasi Well-Known Text-nya. |
| override [Clone](../../aspose.gis.geometries/curvepolygon/clone/)() | Mengkloning instance ini. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Menentukan apakah geometri ini menutupi geometri yang ditentukan. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan saling bersilangan. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Mengurangkan geometri yang ditentukan dari geometri ini. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Menentukan apakah geometri ini tidak berpotongan dengan geometri yang ditentukan. |
| [Equals](../../aspose.gis.geometries/curvepolygon/equals/#equals)(ICurvePolygon) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [Equals](../../aspose.gis.geometries/curvepolygon/equals/#equals_1)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Menghitung luas geometri ini. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Menghitung wilayah buffer di sekitar geometri ini. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Menghitung centroid geometri ini. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Menghitung convex hull geometri ini. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Menghitung dan mengembalikan batas wilayah geometri ini. |
| override [GetHashCode](../../aspose.gis.geometries/curvepolygon/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [GetInteriorRing](../../aspose.gis.geometries/curvepolygon/getinteriorring/)(int) | Mendapatkan cincin dalam berdasarkan indeksnya. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Menghitung panjang geometri ini. |
| override [GetPointOnSurface](../../aspose.gis.geometries/curvepolygon/getpointonsurface/)() | Menemukan titik yang dijamin berada pada poligon melengkung ini. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Membangun irisan antara geometri ini dan geometri yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Menentukan apakah matriks irisan DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Membulatkan koordinat M ke jumlah digit pecahan yang ditentukan. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Membulatkan koordinat X dan Y ke jumlah digit pecahan yang ditentukan. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Membulatkan koordinat Z ke jumlah digit pecahan yang ditentukan. |
| override [SetEmpty](../../aspose.gis.geometries/curvepolygon/setempty/)() | Membuat [`Geometry`](../geometry/) ini kosong. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Menentukan apakah geometri ini secara spasial berisi geometri yang ditentukan. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Membangun selisih simetris antara geometri ini dan geometri yang ditentukan. |
| [ToEditable](../../aspose.gis.geometries/curvepolygon/toeditable/#toeditable)() | Mendapatkan salinan yang dapat diedit dari geometri ini. (3 metode) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)() | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default. (2 metode) |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)(double) | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan. (2 metode) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Menerjemahkan geometri ini ke representasi Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Menggabungkan geometri ini dan geometri yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Menentukan apakah geometri ini berada dalam rentang yang ditentukan. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Menentukan apakah geometri ini berada dalam geometri yang ditentukan. |
| [operator ==](../../aspose.gis.geometries/curvepolygon/op_equality/) | Mengimplementasikan operator ==. |
| [operator !=](../../aspose.gis.geometries/curvepolygon/op_inequality/) | Mengimplementasikan operator !=. |

### Lihat Juga

* class [Surface](../surface/)
* interface [ICurvePolygon](../icurvepolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


