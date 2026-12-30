---
title: "Sınıf GeoJsonSeqOptions"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.GeoJsonSeq.GeoJsonSeqOptions sınıfı. GeoJsonSeq için sürücüye özgü seçenekler"
type: docs
weight: 1920
url: /tr/net/aspose.gis.formats.geojsonseq/geojsonseqoptions/
---
## GeoJsonSeqOptions class

GeoJsonSeq için sürücüye özgü seçenekler.

```csharp
public class GeoJsonSeqOptions : DriverOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GeoJsonSeqOptions](geojsonseqoptions/)() | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/arrayasstring/) { get; set; } | JSon dizi (string, tamsayı veya gerçek) değerlerini string olarak ortaya çıkarmak isteyip istemediği. |
| [AttributesSkip](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/attributesskip/) { get; set; } | özelliklerin çevirisini kontrol eder: evet - tüm özellikleri atla |
| [AutoId](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/autoid/) { get; set; } | Kimlikleri otomatik oluştur |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Her geometri içinde kapatılmamış bir LinearRing'i kapatıp kapatmayacağını belirler. Varsayılan `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Geometrinin her segmentine ortada yeni bir nokta ekleyip eklemeyeceğini belirler. Varsayılan `false`. |
| [DateAsString](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/dateasstring/) { get; set; } | JSon tarih/saat/tarih-saat değerlerini string olarak ortaya çıkarmak isteyip istemediği. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Her geometri içinde yakın noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) için mesafeyi belirler. Varsayılan `0`. |
| [GeometryAsCollection](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/geometryascollection/) { get; set; } | geometrilerin çevirisini kontrol eder: evet - geometrileri GeometryCollection türüyle sar |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda M koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/nestedpropertiesseparator/) { get; set; } | İç içe özellik bileşenlerini ayırmak için kullanılan bir dizeyi alır veya ayarlar. Varsayılan "_". |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Her geometri içinde aynı segmentte bulunan noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) için mesafeyi belirler. Varsayılan `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler. `true` olarak ayarlanırsa, geometriler katmana eklendiğinde her biri için [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) çağrılır ve doğrulama başarısız olursa ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false`), [`GisException`](../../aspose.gis/gisexception/) fırlatılır. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojsonseq/geojsonseqoptions/writeunsetattribute/) { get; set; } | Ayarlanmamış özellikleri 'null' değeri ekleyerek yazıp yazmayacağı |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda X ve Y koordinatlarına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda Z koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |

### Ayrıca Bakınız

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../aspose.gis.formats.geojsonseq/)
* assembly [Aspose.GIS](../../)


