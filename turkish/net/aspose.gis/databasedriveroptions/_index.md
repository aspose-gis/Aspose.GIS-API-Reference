---
title: "DatabaseDriverOptions sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.DatabaseDriverOptions sınıfı. DatabaseDriver için seçenekler"
type: docs
weight: 1420
url: /tr/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

[`DatabaseDriver`](../databasedriver/) için seçenekler.

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Her geometri içinde kapatılmamış bir LinearRing'i kapatıp kapatmayacağını belirler. Varsayılan `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Geometrinin her segmentine ortada yeni bir nokta ekleyip eklemeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Her geometri içinde yakın noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../driveroptions/deletenearpoints/) için mesafeyi belirler. Varsayılan değer `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/) M koordinatına, geometriler [`VectorLayer`](../vectorlayer/) eklendiğinde veya [`VectorLayer`](../vectorlayer/) okunduğunda uygulanacak. Varsayılan değer [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Her geometri içinde aynı segmentte bulunan noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../driveroptions/simplifysegments/) için mesafeyi belirler. Varsayılan değer `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Bilinmeyen geometrilerin veritabanı SRS'sinin katmana eklendiğinde nasıl ele alınacağını belirler. Varsayılan değer ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler. `true` olarak ayarlanırsa, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) katmana eklendiğinde her geometrinin doğruluğu kontrol edilir ve doğrulama başarısız olursa ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false`), [`GisException`](../gisexception/) fırlatılır. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/) X ve Y koordinatlarına, geometriler [`VectorLayer`](../vectorlayer/) eklendiğinde veya [`VectorLayer`](../vectorlayer/) okunduğunda uygulanacak. Varsayılan değer [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | [`PrecisionModel`](../precisionmodel/) Z koordinatına, geometriler [`VectorLayer`](../vectorlayer/) eklendiğinde veya [`VectorLayer`](../vectorlayer/) okunduğunda uygulanacak. Varsayılan değer [`Exact`](../precisionmodel/exact/). |

### Ayrıca Bakınız

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


