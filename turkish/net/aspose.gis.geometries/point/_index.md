---
title: "Sınıf Point"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Geometries.Point sınıfı. Bir Point, koordinat uzayında tek bir konumu temsil eder."
type: docs
weight: 2970
url: /tr/net/aspose.gis.geometries/point/
---
## Point class

`Point` koordinat uzayında tek bir konumu temsil eder.

```csharp
public class Point : Geometry, IPoint
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Point](point/#constructor)() | `Point` sınıfının yeni bir örneğini başlatır. |
| [Point](point/#constructor_1)(IPoint) | `Point` sınıfının yeni bir örneğini başlatır. |
| [Point](point/#constructor_2)(double, double) | `Point` sınıfının yeni bir örneğini başlatır. |
| [Point](point/#constructor_3)(double, double, double) | `Point` sınıfının yeni bir örneğini başlatır. |
| [Point](point/#constructor_4)(double, double, double, double) | `Point` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Bu [`Geometry`](../geometry/) için koordinat boyutlarının sayısını alır. |
| override [Dimension](../../aspose.gis.geometries/point/dimension/) { get; } | Bu [`Geometry`](../geometry/) için topolojik boyutu alır. |
| override [GeometryType](../../aspose.gis.geometries/point/geometrytype/) { get; } | Geometrinin türünü alır. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Bu geometrinin eğri (doğrusal olmayan) geometri içerip içermediğini gösteren bir değer alır. |
| override [HasM](../../aspose.gis.geometries/point/hasm/) { get; set; } | Bu örneğin bir M koordinatına sahip olup olmadığını gösteren bir değeri alır. |
| override [HasZ](../../aspose.gis.geometries/point/hasz/) { get; set; } | Bu örneğin Z koordinatına sahip olup olmadığını gösteren bir değer alır. |
| virtual [IsEmpty](../../aspose.gis.geometries/geometry/isempty/) { get; } | Bu örneğin boş olup olmadığını gösteren bir değer alır. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Bu örneğin SFA açısından basit olup olmadığını gösteren bir değer alır. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Bu örneğin geçerli olup olmadığını gösteren bir değer alır. |
| [M](../../aspose.gis.geometries/point/m/) { get; set; } | m-koordinatı için bir değeri alır veya ayarlar. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/point/spatialreferencesystem/) { get; set; } | Bu örneğin SpatialReferenceSystem'ini alır. Bu özellik `null` olabilir, SpatialReferenceSystem bilinmiyorsa. Yeni bir SpatialReferenceSystem atamak herhangi bir koordinat dönüşümü yapmaz, yalnızca referans değişir. |
| [X](../../aspose.gis.geometries/point/x/) { get; set; } | x-koordinatı için bir değeri alır veya ayarlar. |
| [Y](../../aspose.gis.geometries/point/y/) { get; set; } | y-koordinatı için bir değeri alır veya ayarlar. |
| [Z](../../aspose.gis.geometries/point/z/) { get; set; } | z-koordinatı için bir değeri alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Bu geometrinin Well-Known Binary temsiline dönüştürür. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Bu geometrinin Well-Known Binary temsiline dönüştürür. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| override [Clone](../../aspose.gis.geometries/point/clone/)() | Bu örneği klonlar. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bu geometrinin belirtilen bir geometri tarafından kapsanıp kapsanmadığını belirler. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bu geometrinin belirtilen bir geometriyi kapsayıp kapsamadığını belirler. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bu geometri ile belirtilen bir geometrinin kesişip kesişmediğini belirler. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Belirtilen bir geometriyi bu geometriden çıkarır. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bu geometrinin belirtilen bir geometriden ayrık olup olmadığını belirler. |
| [Equals](../../aspose.gis.geometries/point/equals/#equals)(IPoint) | Geçerli nesnenin aynı türdeki başka bir nesneye eşit olup olmadığını gösterir. |
| override [Equals](../../aspose.gis.geometries/point/equals/#equals_1)(object) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Bu geometrinin alanını hesaplar. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Bu geometrinin etrafında bir tampon bölge hesaplar. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Bu geometrinin merkez noktasını hesaplar. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Bu geometrinin konveks kılıfını hesaplar. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Bu geometri ile belirtilen bir geometri arasındaki minimum mesafeyi hesaplar. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Bu geometrinin sınırlayıcı kapsamını hesaplar ve döndürür. |
| override [GetHashCode](../../aspose.gis.geometries/point/gethashcode/)() | Varsayılan hash işlevi olarak hizmet verir. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Bu geometrinin uzunluğunu hesaplar. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Bu geometri ile belirtilen geometri arasında bir kesişim oluşturur. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bu geometrinin belirtilen kapsamla kesişip kesişmediğini belirler. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bu geometri ile belirtilen geometrinin kesişip kesişmediğini belirler. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bu geometrinin belirtilen geometriyle örtüşüp örtüşmediğini belirler. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bu geometri ve belirtilen geometri için DE-9IM kesişim matrisinin sağlanan desenle eşleşip eşleşmediğini belirler. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Bu geometrinin çizgileri olarak temsil edilen çokgenleri alır. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M koordinatını belirtilen sayıda kesirli basamağa yuvarlar. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X ve Y koordinatlarını belirtilen sayıda kesirli basamağa yuvarlar. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z koordinatını belirtilen sayıda kesirli basamağa yuvarlar. |
| override [SetEmpty](../../aspose.gis.geometries/point/setempty/)() | Bu [`Geometry`](../geometry/) nesnesini boş hâle getirir. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bu geometrinin belirtilen geometriyi mekânsal olarak içerip içermediğini belirler. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bu geometrinin belirtilen geometriyle mekânsal olarak eşit olup olmadığını belirler. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Bu geometri ile belirtilen geometri arasında simetrik fark oluşturur. |
| [ToEditable](../../aspose.gis.geometries/point/toeditable/#toeditable_1)() | Bu geometrinin düzenlenebilir bir kopyasını alır. (2 yöntem) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Bu geometrinin düzenlenebilir bir kopyasını alır. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/)() | Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/)(double) | Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Bu geometriyi Svg temsiline dönüştürür. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bu geometri ile belirtilen geometrinin temas edip etmediğini belirler. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Bu geometriyi ve belirtilen geometriyi birleştirir. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bu geometrinin belirtilen kapsam içinde olup olmadığını belirler. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bu geometrinin belirtilen geometri içinde olup olmadığını belirler. |
| [operator ==](../../aspose.gis.geometries/point/op_equality/) | == operatörünü uygular. |
| [operator !=](../../aspose.gis.geometries/point/op_inequality/) | != operatörünü uygular. |

### Ayrıca Bakınız

* class [Geometry](../geometry/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


