---
title: "Sınıf GpxOptions"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.Gpx.GpxOptions sınıf. Sürücüye özgü seçenekler GPX formatı için"
type: docs
weight: 1980
url: /tr/net/aspose.gis.formats.gpx/gpxoptions/
---
## GpxOptions class

GPX formatı için sürücüye özgü seçenekler.

```csharp
public class GpxOptions : DriverOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GpxOptions](gpxoptions/)() | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Her geometri içinde kapatılmamış bir LinearRing'i kapatıp kapatmayacağını belirler. Varsayılan `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Geometrinin her segmentine ortada yeni bir nokta ekleyip eklemeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Her geometri içinde yakın noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) için mesafeyi belirler. Varsayılan `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| [MAttribute](../../aspose.gis.formats.gpx/gpxoptions/mattribute/) { get; set; } | Hangi GPX özniteliğinin yol noktaları, rota noktaları ve iz noktaları için 'M' koordinatı olarak dışa aktarılacağını belirler. Davranış, [`ZAttribute`](./zattribute/) ile aynı olup, varsayılan değer `null`dır. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda M koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [NestedAttributeSeparator](../../aspose.gis.formats.gpx/gpxoptions/nestedattributeseparator/) { get; } | İç içe öznitelik adını ve indekslerini ayırmak için bir dize. Varsayılan değer çift alt çizgi "__". |
| [ReadNestedAttributes](../../aspose.gis.formats.gpx/gpxoptions/readnestedattributes/) { get; set; } | GPX noktalarının ('trkpt' ve 'rtept' gibi) iç öznitelik içerip içermediğini ve okunup okunmayacağını belirler. Varsayılan değer `false`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Her geometri içinde aynı segmentte bulunan noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) için mesafeyi belirler. Varsayılan `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler. `true` olarak ayarlanırsa, geometriler katmana eklendiğinde her biri için [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) çağrılır ve doğrulama başarısız olursa ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false`), [`GisException`](../../aspose.gis/gisexception/) fırlatılır. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda X ve Y koordinatlarına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [ZAttribute](../../aspose.gis.formats.gpx/gpxoptions/zattribute/) { get; set; } | Hangi GPX özniteliğinin yol noktaları, rota noktaları ve iz noktaları için 'Z' koordinatı olarak dışa aktarılacağını belirler. `null` ise - hiçbir öznitelik 'Z' koordinatı olarak dışa aktarılmaz. Varsayılan değer "ele". Olası değerler, çift sayı olarak temsil edilebilen tüm GPX XML özniteliklerinin adlarıdır (örn. "speed", "magvar", "geoidheight" vb.). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda Z koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |

### Ayrıca Bakınız

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gpx](../../aspose.gis.formats.gpx/)
* assembly [Aspose.GIS](../../)


