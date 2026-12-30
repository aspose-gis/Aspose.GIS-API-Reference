---
title: "Sınıf TopoJsonOptions"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.TopoJson.TopoJsonOptions sınıfı. TopoJSON formatı için sürücüye özgü seçenekler"
type: docs
weight: 2370
url: /tr/net/aspose.gis.formats.topojson/topojsonoptions/
---
## TopoJsonOptions class

TopoJSON formatı için sürücüye özgü seçenekler.

```csharp
public class TopoJsonOptions : DriverOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [TopoJsonOptions](topojsonoptions/)() | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Her geometri içinde kapatılmamış bir LinearRing'i kapatıp kapatmayacağını belirler. Varsayılan `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Geometrinin her segmentine ortada yeni bir nokta ekleyip eklemeyeceğini belirler. Varsayılan `false`. |
| [DefaultObjectName](../../aspose.gis.formats.topojson/topojsonoptions/defaultobjectname/) { get; set; } | Özelliklerin varsayılan olarak yerleştirildiği nesnenin adı. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Her geometri içinde yakın noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) için mesafeyi belirler. Varsayılan `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda M koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [NestedPropertiesSeparator](../../aspose.gis.formats.topojson/topojsonoptions/nestedpropertiesseparator/) { get; set; } | İç içe özellik bileşenlerini ayırmak için kullanılan bir dizeyi alır veya ayarlar. Varsayılan "_". |
| [ObjectNameAttribute](../../aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/) { get; set; } | Bir özelliği içeren nesnenin adını yansıtan özniteliğin adı. |
| [QuantizationNumber](../../aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/) { get; set; } | Çıktı TopoJSON'da koordinatları kantitlemek ve yayları delta kodlamak için kullanılacak kantitleme sayısını belirtir. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Her geometri içinde aynı segmentte bulunan noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) için mesafeyi belirler. Varsayılan `0`. |
| [Transform](../../aspose.gis.formats.topojson/topojsonoptions/transform/) { get; set; } | Çıktı TopoJSON'da koordinatları kantitlemek ve yayları delta kodlamak için kullanılacak dönüştürme nesnesini belirtir. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler. `true` olarak ayarlanırsa, geometriler katmana eklendiğinde her biri için [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) çağrılır ve doğrulama başarısız olursa ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false`), [`GisException`](../../aspose.gis/gisexception/) fırlatılır. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda X ve Y koordinatlarına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda Z koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |

### Ayrıca Bakınız

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.TopoJson](../../aspose.gis.formats.topojson/)
* assembly [Aspose.GIS](../../)


