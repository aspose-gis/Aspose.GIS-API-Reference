---
title: "GpxOptions Sınıfı"
type: docs
weight: 20
url: /tr/python-net/aspose.gis.formats.gpx/gpxoptions/
---

**Summary:** Driver-specific options for GPX format.

**Module:** [aspose.gis.formats.gpx](/psd/python-net/aspose.gis.formats.gpx/)

**Full Name:** aspose.gis.formats.gpx.GpxOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [GpxOptions()](#GpxOptions__1) | Yeni bir örnek oluştur. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | Her geometride kapatılmamış bir [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) kapatılıp kapatılmayacağını belirler. Varsayılan değer <see langword="false" />. |
| create_midpoints | bool | r/w | Her geometri segmentine ortada yeni bir nokta eklenip eklenmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| delete_near_points | bool | r/w | Her geometride yakın noktaların silinip silinmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| delete_near_points_distance | double | r/w | [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/) için mesafeyi belirler. Varsayılan değer <see langword="0" />. |
| linearization_tolerance | double | r/w | Eğri geometrileri doğrusal hale getirmek için kullanılacak bir tolerans. |
| m_attribute | string | r/w | Waypoints, route points ve track points'in 'M' koordinatı olarak hangi GPX özelliğinin dışa aktarılacağını belirler.<br/>            Davranış, [GpxOptions.z_attribute](/psd/python-net/aspose.gis.formats.gpx/gpxoptions/) ile aynı olup, varsayılan değer <see langword=\"null\" />'dır. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | M koordinatına uygulanacak bir [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)<br/>            geometriler [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eklendiğinde veya [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) den okunduğunda.<br/>            Varsayılan değer [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| nested_attribute_separator | dize | r | İç içe özellik adını ve indekslerini ayırmak için kullanılan bir dizedir. Varsayılan değer çift alt çizgi \"__\"'dir. |
| read_nested_attributes | bool | r/w | GPX noktalarının, örneğin 'trkpt' ve 'rtept', iç özellikler içerip içermediğini ve okunup okunmayacağını belirler. Varsayılan değer <see langword=\"false\" />'dır. |
| simplify_segments | bool | r/w | Her geometride aynı segment üzerinde bulunan noktaların silinip silinmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| simplify_segments_distance | double | r/w | [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/) için mesafeyi belirler. Varsayılan değer <see langword="0" />. |
| validate_geometries_on_write | bool | r/w | Geometrilerin katmana eklendiğinde doğrulanıp doğrulanmayacağını belirler.<br/>            <see langword="true" /> olarak ayarlanırsa, [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) katmana eklendiğinde her geometride çağrılır ve doğrulama başarısız olursa ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) <see langword="false" />), [GisException](/psd/python-net/aspose.gis/gisexception/) fırlatılır. |
| write_polygons_as_lines | bool | r/w | Poligon veya çoklu poligonun linestring'e dönüştürülmesine izin verilip verilmeyeceğini belirler. Varsayılan değer <see langword="false" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | X ve Y koordinatlarına uygulanacak bir [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)<br/>            geometriler [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eklendiğinde veya [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) den okunduğunda.<br/>            Varsayılan değer [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_attribute | dize | r/w | Waypoints, route points ve track points'in 'Z' koordinatı olarak hangi GPX özelliğinin dışa aktarılacağını belirler.<br/>            Eğer <see langword=\"null\" /> ise - hiçbir özellik 'Z' koordinatı olarak dışa aktarılmaz.<br/>            Varsayılan değer \"ele\"'dir.<br/>            Olası değerler, çift olarak temsil edilebilen tüm GPX XML özelliklerinin adlarıdır (örn. \"speed\", \"magvar\", \"geoidheight\" vb.). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | Z koordinatına uygulanacak bir [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/)<br/>            geometriler [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) eklendiğinde veya [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) den okunduğunda.<br/>            Varsayılan değer [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GpxOptions() {#GpxOptions__1}


```
 GpxOptions() 
```

Yeni bir örnek oluştur.

