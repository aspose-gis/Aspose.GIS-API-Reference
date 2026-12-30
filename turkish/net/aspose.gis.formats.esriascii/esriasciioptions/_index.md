---
title: "Sınıf EsriAsciiOptions"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.EsriAscii.EsriAsciiOptions sınıfı. EsriAscii formatı için sürücüye özgü seçenekler"
type: docs
weight: 1810
url: /tr/net/aspose.gis.formats.esriascii/esriasciioptions/
---
## EsriAsciiOptions class

EsriAscii formatı için sürücüye özgü seçenekler.

```csharp
public class EsriAsciiOptions : RasterDriverOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [EsriAsciiOptions](esriasciioptions/)() | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Her geometri içinde kapatılmamış bir LinearRing'i kapatıp kapatmayacağını belirler. Varsayılan `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Geometrinin her segmentine ortada yeni bir nokta ekleyip eklemeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Her geometri içinde yakın noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) için mesafeyi belirler. Varsayılan `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda M koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Her geometri içinde aynı segmentte bulunan noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) için mesafeyi belirler. Varsayılan `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler. `true` olarak ayarlanırsa, geometriler katmana eklendiğinde her biri için [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) çağrılır ve doğrulama başarısız olursa ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false`), [`GisException`](../../aspose.gis/gisexception/) fırlatılır. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda X ve Y koordinatlarına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda Z koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |

### Ayrıca Bakınız

* class [RasterDriverOptions](../../aspose.gis/rasterdriveroptions/)
* namespace [Aspose.Gis.Formats.EsriAscii](../../aspose.gis.formats.esriascii/)
* assembly [Aspose.GIS](../../)


