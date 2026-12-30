---
title: "Sınıf GeoJsonOptions"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Formats.GeoJson.GeoJsonOptions sınıfı. GeoJSON biçimi için sürücüye özgü seçenekler"
type: docs
weight: 1900
url: /tr/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

GeoJSON formatı için sürücüye özgü seçenekler.

```csharp
public class GeoJsonOptions : DriverOptions
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | Yeni bir örnek oluştur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | JSon dizi (string, tamsayı veya gerçek) değerlerini string olarak ortaya çıkarmak isteyip istemediği. |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | özelliklerin çevirisini kontrol eder: evet - tüm özellikleri atla |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | Kimlikleri otomatik oluştur |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Her geometri içinde kapatılmamış bir LinearRing'i kapatıp kapatmayacağını belirler. Varsayılan `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Geometrinin her segmentine ortada yeni bir nokta ekleyip eklemeyeceğini belirler. Varsayılan `false`. |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | JSon tarih/saat/tarih-saat değerlerini string olarak ortaya çıkarmak isteyip istemediği. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Her geometri içinde yakın noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/) için mesafeyi belirler. Varsayılan `0`. |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | Özellik koleksiyonu seviyesindeki açıklama (katman oluşturma için) |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | geometrilerin çevirisini kontrol eder: evet - geometrileri GeometryCollection türüyle sar |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda M koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | Özellik koleksiyonu seviyesindeki ad (katman oluşturma için) |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | İç içe özellik bileşenlerini ayırmak için kullanılan bir dizeyi alır veya ayarlar. Varsayılan "_". |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | Bounding Box'ların ('bbox') 'bbox_0', 'bbox_1' vb. adlarla öznitelik olarak okunup okunmayacağını belirler. Varsayılan değer `false`. [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) dizesi bbox_0, bbox_1,.. adlarında kullanılır. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Her geometri içinde aynı segmentte bulunan noktaları silip silmeyeceğini belirler. Varsayılan `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/) için mesafeyi belirler. Varsayılan `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler. `true` olarak ayarlanırsa, geometriler katmana eklendiğinde her biri için [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) çağrılır ve doğrulama başarısız olursa ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) `false`), [`GisException`](../../aspose.gis/gisexception/) fırlatılır. |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | GeoJSON nesnelerinin Geometrileri için koordinat aralığı bilgisi içerip içermeyeceğini belirler. `true` olarak ayarlanırsa, katmana eklendiğinde her geometri (null olmayan) için bir \"bbox\" üyesi oluşturulur. Varsayılan değer `false`. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | Ayarlanmamış özellikleri 'null' değeri ekleyerek yazıp yazmayacağı |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda X ve Y koordinatlarına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Bir [`PrecisionModel`](../../aspose.gis/precisionmodel/) geometriler [`VectorLayer`](../../aspose.gis/vectorlayer/) eklendiğinde veya [`VectorLayer`](../../aspose.gis/vectorlayer/) den okunduğunda Z koordinatına uygulanacak bir modeldir. Varsayılan değer [`Exact`](../../aspose.gis/precisionmodel/exact/)dir. |

### Ayrıca Bakınız

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)


