---
title: "Sınıf Polygon"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Geometries.Polygon sınıfı. Bir Polygon, 1 dış sınır ve 0 veya daha fazla iç sınır ile tanımlanan bir düzlemsel yüzeydir"
type: docs
weight: 2980
url: /tr/net/aspose.gis.geometries/polygon/
---
## Polygon class

`Polygon` bir düzlemsel yüzeydir, 1 dış sınır ve 0 veya daha fazla iç sınır ile tanımlanır.

```csharp
public class Polygon : Surface, IPolygon
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Polygon](polygon/#constructor)() | `Polygon` sınıfının yeni bir örneğini başlatır. |
| [Polygon](polygon/#constructor_1)(ILinearRing) | `Polygon` sınıfının yeni bir örneğini başlatır. |
| [Polygon](polygon/#constructor_2)(ILinearRing, IEnumerable&lt;ILinearRing&gt;) | `Polygon` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Bu [`Geometry`](../geometry/) için koordinat boyutlarının sayısını alır. |
| [Dimension](../../aspose.gis.geometries/surface/dimension/) { get; } | Bu [`Geometry`](../geometry/) için topolojik boyutu alır. |
| [ExteriorRing](../../aspose.gis.geometries/polygon/exteriorring/) { get; set; } | Dış halkayı alır. |
| override [GeometryType](../../aspose.gis.geometries/polygon/geometrytype/) { get; } | Geometrinin türünü alır. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Bu geometrinin eğri (doğrusal olmayan) geometri içerip içermediğini gösteren bir değer alır. |
| override [HasM](../../aspose.gis.geometries/polygon/hasm/) { get; set; } | Bu örneğin M koordinatına sahip olup olmadığını gösteren bir değer alır. |
| override [HasZ](../../aspose.gis.geometries/polygon/hasz/) { get; set; } | Bu örneğin Z koordinatına sahip olup olmadığını gösteren bir değer alır. |
| [InteriorRingsCount](../../aspose.gis.geometries/polygon/interiorringscount/) { get; } | İç halkaların sayısını alır. |
| override [IsEmpty](../../aspose.gis.geometries/polygon/isempty/) { get; } | Bu örneğin boş olup olmadığını gösteren bir değer alır. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Bu örneğin SFA açısından basit olup olmadığını gösteren bir değer alır. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Bu örneğin geçerli olup olmadığını gösteren bir değer alır. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/polygon/spatialreferencesystem/) { get; set; } | Bu örneğin SpatialReferenceSystem'ini alır. Bu özellik `null` olabilir, SpatialReferenceSystem bilinmiyorsa. Yeni bir SpatialReferenceSystem atamak herhangi bir koordinat dönüşümü yapmaz, yalnızca referans değişir. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddInteriorRing](../../aspose.gis.geometries/polygon/addinteriorring/)(ILinearRing) | Bir iç halka ekler. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Bu geometrinin Well-Known Binary temsiline dönüştürür. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Bu geometrinin Well-Known Binary temsiline dönüştürür. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| override [Clone](../../aspose.gis.geometries/polygon/clone/)() | Bu örneği klonlar. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bu geometrinin belirtilen bir geometri tarafından kapsanıp kapsanmadığını belirler. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bu geometrinin belirtilen bir geometriyi kapsayıp kapsamadığını belirler. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bu geometri ile belirtilen bir geometrinin kesişip kesişmediğini belirler. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Belirtilen bir geometriyi bu geometriden çıkarır. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bu geometrinin belirtilen bir geometriden ayrık olup olmadığını belirler. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals)(ICurvePolygon) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals_1)(IPolygon) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| override [Equals](../../aspose.gis.geometries/polygon/equals/#equals_2)(object) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Bu geometrinin alanını hesaplar. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Bu geometrinin etrafında bir tampon bölge hesaplar. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Bu geometrinin merkez noktasını hesaplar. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Bu geometrinin konveks kılıfını hesaplar. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Bu geometri ile belirtilen bir geometri arasındaki minimum mesafeyi hesaplar. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Bu geometrinin sınırlayıcı kapsamını hesaplar ve döndürür. |
| override [GetHashCode](../../aspose.gis.geometries/polygon/gethashcode/)() | Varsayılan hash işlevi olarak hizmet verir. |
| [GetInteriorRing](../../aspose.gis.geometries/polygon/getinteriorring/)(int) | İç halkayı indeksine göre alır. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Bu geometrinin uzunluğunu hesaplar. |
| override [GetPointOnSurface](../../aspose.gis.geometries/polygon/getpointonsurface/)() | Bu çokgen üzerinde kesin olarak bulunacak bir nokta bulur. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Bu geometri ile belirtilen geometri arasında bir kesişim oluşturur. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bu geometrinin belirtilen kapsamla kesişip kesişmediğini belirler. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bu geometri ile belirtilen geometrinin kesişip kesişmediğini belirler. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bu geometrinin belirtilen geometriyle örtüşüp örtüşmediğini belirler. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bu geometri ve belirtilen geometri için DE-9IM kesişim matrisinin sağlanan desenle eşleşip eşleşmediğini belirler. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Bu geometrinin çizgileri olarak temsil edilen çokgenleri alır. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M koordinatını belirtilen sayıda kesirli basamağa yuvarlar. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X ve Y koordinatlarını belirtilen sayıda kesirli basamağa yuvarlar. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z koordinatını belirtilen sayıda kesirli basamağa yuvarlar. |
| override [SetEmpty](../../aspose.gis.geometries/polygon/setempty/)() | Bu [`Geometry`](../geometry/) nesnesini boş hâle getirir. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bu geometrinin belirtilen geometriyi mekânsal olarak içerip içermediğini belirler. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bu geometrinin belirtilen geometriyle mekânsal olarak eşit olup olmadığını belirler. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Bu geometri ile belirtilen geometri arasında simetrik fark oluşturur. |
| [ToEditable](../../aspose.gis.geometries/polygon/toeditable/#toeditable_1)() | Bu geometrinin düzenlenebilir bir kopyasını alır. (3 yöntem) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Bu geometrinin düzenlenebilir bir kopyasını alır. |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)() | Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. (2 yöntem) |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)(double) | Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. (2 yöntem) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Bu geometriyi Svg temsiline dönüştürür. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bu geometri ile belirtilen geometrinin temas edip etmediğini belirler. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Bu geometriyi ve belirtilen geometriyi birleştirir. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bu geometrinin belirtilen kapsam içinde olup olmadığını belirler. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bu geometrinin belirtilen geometri içinde olup olmadığını belirler. |
| [operator ==](../../aspose.gis.geometries/polygon/op_equality/) | == operatörünü uygular. |
| [operator !=](../../aspose.gis.geometries/polygon/op_inequality/) | != operatörünü uygular. |

### Ayrıca Bakınız

* class [Surface](../surface/)
* interface [IPolygon](../ipolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


