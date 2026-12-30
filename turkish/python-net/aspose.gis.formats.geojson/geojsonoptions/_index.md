---
title: "GeoJsonOptions Sınıfı"
type: docs
weight: 20
url: /tr/python-net/aspose.gis.formats.geojson/geojsonoptions/
---

**Summary:** Driver-specific options for GeoJSON format.

**Module:** [aspose.gis.formats.geojson](/psd/python-net/aspose.gis.formats.geojson/)

**Full Name:** aspose.gis.formats.geojson.GeoJsonOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [GeoJsonOptions()](#GeoJsonOptions__1) | Yeni bir örnek oluştur. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| array_as_string | bool | r/w | JSon dizi string, tamsayı veya gerçek sayılarını string olarak ortaya çıkarmak isteyip istemediği. |
| attributes_skip | bool | r/w | özelliklerin çevirisini kontrol eder: evet - tüm özellikleri atla |
| auto_id | [AutoIds](/psd/python-net/aspose.gis/autoids) | r/w | Kimlikleri otomatik oluştur |
| close_linear_ring | bool | r/w | Her geometride kapatılmamış bir [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) kapatılıp kapatılmayacağını belirler. Varsayılan değer <see langword="false" />. |
| create_midpoints | bool | r/w | Her geometri segmentine ortada yeni bir nokta eklenip eklenmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| date_as_string | bool | r/w | JSon tarih/zaman/tarih-zaman değerlerini string olarak ortaya çıkarmak isteyip istemediği. |
| delete_near_points | bool | r/w | Her geometride yakın noktaların silinip silinmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| delete_near_points_distance | double | r/w | [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/) için mesafeyi belirler. Varsayılan değer <see langword="0" />. |
| açıklama | dize | r/w | Özellik koleksiyonu seviyesindeki açıklama (katman oluşturma için) |
| geometry_as_collection | bool | r/w | geometrilerin çevirisini kontrol et: evet - geometrileri GeometryCollection türüyle sarmala |
| linearization_tolerance | double | r/w | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | M koordinatına uygulanacak bir [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)<br/>            geometriler [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eklendiğinde veya [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) den okunduğunda.<br/>            Varsayılan değer [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| ad | dize | r/w | Özellik koleksiyonu seviyesindeki ad (katman oluşturma için) |
| nested_properties_separator | dize | r/w | İç içe öznitelik bileşenlerini ayırmak için kullanılan bir dizeyi alır veya ayarlar.<br/>            Varsayılan değer "_". |
| read_bounding_boxes | bool | r/w | Bounding Box'ların ('bbox') 'bbox_0', 'bbox_1' vb. adlarıyla öznitelik olarak okunup okunmayacağını belirler.<br/>            Varsayılan değer <see langword="false" />'dur.<br/>            [GeoJsonOptions.nested_properties_separator](/psd/python-net/aspose.gis.formats.geojson/geojsonoptions/) dizesi bbox_0, bbox_1,.. adlarında kullanılır. |
| simplify_segments | bool | r/w | Her geometride aynı segment üzerinde bulunan noktaların silinip silinmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| simplify_segments_distance | double | r/w | [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/) için mesafeyi belirler. Varsayılan değer <see langword="0" />. |
| validate_geometries_on_write | bool | r/w | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler.<br/>            <see langword="true" /> olarak ayarlanırsa, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) katmana eklendiğinde her geometride çağrılır ve doğrulama başarısız olursa ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) <see langword="false" />), [GisException](/psd/python-net/aspose.gis/gisexception/) fırlatılır. |
| write_bounding_boxes | bool | r/w | GeoJSON nesnelerinin Geometrileri için koordinat aralığı bilgisi içerip içermeyeceğini belirler.<br/>            <see langword="true" /> olarak ayarlanırsa, katmana eklendiğinde her geometri (null olmayan) için bir "bbox" üyesi oluşturulur.<br/>            Varsayılan değer <see langword="false" />'dur. |
| write_polygons_as_lines | bool | r/w | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| write_unset_attribute | bool | r/w | Ayarlanmamış özniteliklerin 'null' değeri eklenerek yazılıp yazılmayacağını belirler |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | X ve Y koordinatlarına uygulanacak bir [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)<br/>            geometriler [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eklendiğinde veya [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) den okunduğunda.<br/>            Varsayılan değer [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Z koordinatına uygulanacak bir [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)<br/>            geometriler [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eklendiğinde veya [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) den okunduğunda.<br/>            Varsayılan değer [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GeoJsonOptions() {#GeoJsonOptions__1}


```
 GeoJsonOptions() 
```

Yeni bir örnek oluştur.

