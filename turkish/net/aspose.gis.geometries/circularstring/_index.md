---
title: "Sınıf CircularString"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Geometries.CircularString sınıfı. Noktalar arasında dairesel ara değerleme ile çoklu köşe eğrisi"
type: docs
weight: 2660
url: /tr/net/aspose.gis.geometries/circularstring/
---
## CircularString class

Noktalar arasında dairesel ara değerleme (interpolasyon) içeren çoklu köşeli bir eğri.

```csharp
public class CircularString : Curve, ICircularString
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [CircularString](circularstring/#constructor)() | `CircularString` sınıfının yeni bir örneğini başlatır. |
| [CircularString](circularstring/#constructor_1)(ICircularString) | `CircularString` sınıfının yeni bir örneğini başlatır. |
| [CircularString](circularstring/#constructor_2)(IEnumerable&lt;IPoint&gt;) | `CircularString` sınıfının yeni bir örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Bu [`Geometry`](../geometry/) için koordinat boyutlarının sayısını alır. |
| [Count](../../aspose.gis.geometries/circularstring/count/) { get; } | `CircularString` içindeki nokta sayısını alır. |
| [Dimension](../../aspose.gis.geometries/curve/dimension/) { get; } | Bu [`Geometry`](../geometry/) için topolojik boyutu alır. |
| override [EndPoint](../../aspose.gis.geometries/circularstring/endpoint/) { get; } | Eğrinin son noktasının bir kopyasını döndürür. |
| override [GeometryType](../../aspose.gis.geometries/circularstring/geometrytype/) { get; } | Geometrinin türünü alır. |
| override [HasCurveGeometry](../../aspose.gis.geometries/circularstring/hascurvegeometry/) { get; } | Bu geometrinin eğri (doğrusal olmayan) geometri içerip içermediğini gösteren bir değer alır. |
| [HasM](../../aspose.gis.geometries/circularstring/hasm/) { get; set; } | Bu örneğin M koordinatına sahip olup olmadığını gösteren bir değer alır. |
| [HasZ](../../aspose.gis.geometries/circularstring/hasz/) { get; set; } | Bu örneğin Z koordinatına sahip olup olmadığını gösteren bir değer alır. |
| [IsClosed](../../aspose.gis.geometries/curve/isclosed/) { get; } | Bir eğrinin kapalı olup olmadığını gösteren bir değer alır. Bir eğri, başlangıç noktası son noktasına eşitse kapalıdır. |
| override [IsEmpty](../../aspose.gis.geometries/circularstring/isempty/) { get; } | Bu örneğin boş olup olmadığını gösteren bir değer alır. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Bu örneğin SFA açısından basit olup olmadığını gösteren bir değer alır. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Bu örneğin geçerli olup olmadığını gösteren bir değer alır. |
| [Item](../../aspose.gis.geometries/circularstring/item/) { get; set; } | Belirtilen indeksteki [`IPoint`](../ipoint/) alır veya ayarlar. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/circularstring/spatialreferencesystem/) { get; set; } | Bu örneğin SpatialReferenceSystem'ini alır. Bu özellik `null` olabilir, eğer SpatialReferenceSystem ayarlanmamışsa. Yeni bir SpatialReferenceSystem atamak herhangi bir koordinat dönüşümü yapmaz, sadece referans değişir. |
| override [StartPoint](../../aspose.gis.geometries/circularstring/startpoint/) { get; } | Eğrinin başlangıç noktasının bir kopyasını döndürür. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint)(IPoint) | Dairesel dizeğin sonuna bir nokta ekler. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_1)(double, double) | Dairesel dizeğin sonuna bir nokta ekler. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_2)(double, double, double) | Dairesel dizeğin sonuna bir nokta ekler. |
| [AddPoint](../../aspose.gis.geometries/circularstring/addpoint/#addpoint_3)(double, double, double, double) | Dairesel dizeğin sonuna bir nokta ekler. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Bu geometrinin Well-Known Binary temsiline dönüştürür. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Bu geometrinin Well-Known Binary temsiline dönüştürür. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Bu geometriyi bir görüntü temsiline dışa aktarır. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Bu geometrinin Well-Known Text temsiline dönüştürür. |
| override [Clone](../../aspose.gis.geometries/circularstring/clone/)() | Bu örneği klonlar. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Bu geometrinin belirtilen bir geometri tarafından kapsanıp kapsanmadığını belirler. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Bu geometrinin belirtilen bir geometriyi kapsayıp kapsamadığını belirler. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Bu geometri ile belirtilen bir geometrinin kesişip kesişmediğini belirler. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Belirtilen bir geometriyi bu geometriden çıkarır. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Bu geometrinin belirtilen bir geometriden ayrık olup olmadığını belirler. |
| [Equals](../../aspose.gis.geometries/circularstring/equals/#equals)(ICircularString) | Geçerli nesnenin aynı türdeki başka bir nesneye eşit olup olmadığını gösterir. |
| override [Equals](../../aspose.gis.geometries/circularstring/equals/#equals_1)(object) | Belirtilen nesnenin geçerli nesneye eşit olup olmadığını belirler. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Bu geometrinin alanını hesaplar. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Bu geometrinin etrafında bir tampon bölge hesaplar. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Bu geometrinin merkez noktasını hesaplar. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Bu geometrinin konveks kılıfını hesaplar. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Bu geometri ile belirtilen bir geometri arasındaki minimum mesafeyi hesaplar. |
| [GetEnumerator](../../aspose.gis.geometries/circularstring/getenumerator/)() | Koleksiyon içinde yineleme yapan bir enumerator döndürür. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Bu geometrinin sınırlayıcı kapsamını hesaplar ve döndürür. |
| override [GetHashCode](../../aspose.gis.geometries/circularstring/gethashcode/)() | Varsayılan hash işlevi olarak hizmet verir. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Bu geometrinin uzunluğunu hesaplar. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Bu geometri ile belirtilen geometri arasında bir kesişim oluşturur. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Bu geometrinin belirtilen kapsamla kesişip kesişmediğini belirler. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Bu geometri ile belirtilen geometrinin kesişip kesişmediğini belirler. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Bu geometrinin belirtilen geometriyle örtüşüp örtüşmediğini belirler. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Bu geometri ve belirtilen geometri için DE-9IM kesişim matrisinin sağlanan desenle eşleşip eşleşmediğini belirler. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Bu geometrinin çizgileri olarak temsil edilen çokgenleri alır. |
| override [Reverse](../../aspose.gis.geometries/circularstring/reverse/)() | Bu `CircularString` içindeki nokta sırasını tersine çevirir. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | M koordinatını belirtilen sayıda kesirli basamağa yuvarlar. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | X ve Y koordinatlarını belirtilen sayıda kesirli basamağa yuvarlar. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Z koordinatını belirtilen sayıda kesirli basamağa yuvarlar. |
| override [SetEmpty](../../aspose.gis.geometries/circularstring/setempty/)() | Bu [`Geometry`](../geometry/) nesnesini boş hâle getirir. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Bu geometrinin belirtilen geometriyi mekânsal olarak içerip içermediğini belirler. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Bu geometrinin belirtilen geometriyle mekânsal olarak eşit olup olmadığını belirler. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Bu geometri ile belirtilen geometri arasında simetrik fark oluşturur. |
| [ToEditable](../../aspose.gis.geometries/circularstring/toeditable/#toeditable)() | Bu geometrinin düzenlenebilir bir kopyasını alır. (3 yöntem) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Bu geometrinin düzenlenebilir bir kopyasını alır. |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)() | Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. (2 yöntem) |
| [ToLinearGeometry](../../aspose.gis.geometries/curve/tolineargeometry/)(double) | Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. (2 yöntem) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Geçerli nesneyi temsil eden bir dize döndürür. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Bu geometriyi Svg temsiline dönüştürür. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Bu geometri ile belirtilen geometrinin temas edip etmediğini belirler. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Bu geometriyi ve belirtilen geometriyi birleştirir. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Bu geometrinin belirtilen kapsam içinde olup olmadığını belirler. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Bu geometrinin belirtilen geometri içinde olup olmadığını belirler. |
| [operator ==](../../aspose.gis.geometries/circularstring/op_equality/) | == operatörünü uygular. |
| [operator !=](../../aspose.gis.geometries/circularstring/op_inequality/) | != operatörünü uygular. |

## Açıklamalar

`CircularString`, uç uca bağlanan bir veya daha fazla dairesel yay segmentinden oluşur. İlk üç nokta ilk segmenti tanımlar. İlk nokta yayının başlangıç noktasıdır. İkinci nokta, başlangıç ya da bitiş noktası olmayan yay üzerindeki herhangi bir ara noktadır. Üçüncü nokta yayının bitiş noktasıdır. Sonraki yaylar yalnızca ara ve bitiş noktalarıyla tanımlanır, çünkü başlangıç noktası önceki segmentin bitiş noktası olarak örtük şekilde tanımlanır.

### Ayrıca Bakınız

* class [Curve](../curve/)
* interface [ICircularString](../icircularstring/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


