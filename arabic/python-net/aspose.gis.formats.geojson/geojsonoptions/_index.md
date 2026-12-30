---
title: "فئة GeoJsonOptions"
type: docs
weight: 20
url: /ar/python-net/aspose.gis.formats.geojson/geojsonoptions/
---

**Summary:** Driver-specific options for GeoJSON format.

**Module:** [aspose.gis.formats.geojson](/psd/python-net/aspose.gis.formats.geojson/)

**Full Name:** aspose.gis.formats.geojson.GeoJsonOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [GeoJsonOptions()](#GeoJsonOptions__1) | إنشاء كائن جديد. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| array_as_string | bool | r/w | ما إذا كان يجب عرض مصفوفات JSON من السلاسل أو الأعداد الصحيحة أو القيم الحقيقية كسلسلة. |
| attributes_skip | bool | r/w | يتحكم في ترجمة السمات: نعم - تخطي جميع السمات |
| auto_id | [AutoIds](/psd/python-net/aspose.gis/autoids) | r/w | إنشاء معرّفات تلقائيًا |
| close_linear_ring | bool | r/w | يحدد ما إذا كان يجب إغلاق حلقة خطية غير مغلقة [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) في كل شكل. القيمة الافتراضية <see langword="false" />. |
| create_midpoints | bool | r/w | يحدد ما إذا كان يجب إضافة نقطة جديدة في الوسط لكل قطعة من الشكل. القيمة الافتراضية <see langword="false" />. |
| date_as_string | bool | r/w | ما إذا كان يجب عرض تاريخ/وقت/تاريخ-وقت JSON كسلسلة. |
| delete_near_points | bool | r/w | يحدد ما إذا كان يجب حذف النقاط القريبة في كل شكل. القيمة الافتراضية <see langword="false" />. |
| delete_near_points_distance | double | r/w | يحدد المسافة لـ [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). القيمة الافتراضية <see langword="0" />. |
| الوصف | string | r/w | الوصف على مستوى مجموعة الميزات (لإنشاء الطبقة) |
| geometry_as_collection | bool | r/w | التحكم في ترجمة الأشكال الهندسية: نعم - تغليف الأشكال الهندسية بنوع GeometryCollection |
| linearization_tolerance | double | r/w | قيمة تسامح تُستخدم لتقويم الأشكال الهندسية المنحنية. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) سيتم تطبيقه على إحداثي M<br/>            عندما تُضاف الأشكال الهندسية إلى [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) أو عندما تُقرأ من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            القيمة الافتراضية هي [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| الاسم | string | r/w | الاسم على مستوى مجموعة الميزات (لإنشاء الطبقة) |
| nested_properties_separator | string | r/w | يحصل أو يعيّن سلسلة تُستخدم لفصل مكونات السمات المتداخلة.<br/>            القيمة الافتراضية هي "_". |
| read_bounding_boxes | bool | r/w | يحدد ما إذا كان يجب قراءة صناديق الحدود ('bbox') كسمات باسم 'bbox_0'، 'bbox_1'، إلخ.<br/>            القيمة الافتراضية هي <see langword=\"false\" />.<br/>            يتم استخدام سلسلة [GeoJsonOptions.nested_properties_separator](/psd/python-net/aspose.gis.formats.geojson/geojsonoptions/) في أسماء bbox_0، bbox_1،.. |
| simplify_segments | bool | r/w | يحدد ما إذا كان سيتم حذف النقاط الواقعة على نفس القطعة في كل شكل هندسي. القيمة الافتراضية هي <see langword="false" />. |
| simplify_segments_distance | double | r/w | يحدد المسافة لـ [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). القيمة الافتراضية هي <see langword="0" />. |
| validate_geometries_on_write | bool | r/w | يحدد ما إذا كان يجب التحقق من صحة الأشكال الهندسية عند إضافتها إلى الطبقة.<br/>            إذا تم تعيينه إلى <see langword="true" />, يتم استدعاء [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) لكل<br/>            شكل هندسي عند إضافته إلى الطبقة، وإذا فشل التحقق ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) هو <see langword="false" />)، يتم رمي [GisException](/psd/python-net/aspose.gis/gisexception/). |
| write_bounding_boxes | bool | r/w | يحدد ما إذا كان يجب تضمين معلومات عن نطاق الإحداثيات لأشكاله الهندسية في كائنات GeoJSON.<br/>            إذا تم تعيينه إلى <see langword=\"true\" />, يتم إنشاء عضو \"bbox\" لكل شكل هندسي (غير فارغ) عند إضافته إلى الطبقة.<br/>            القيمة الافتراضية هي <see langword=\"false\" />. |
| write_polygons_as_lines | bool | r/w | يحدد ما إذا كان تحويل المضلع أو المضلع المتعدد إلى خط مسار مسموحًا به. القيمة الافتراضية هي <see langword="false" />. |
| write_unset_attribute | bool | r/w | ما إذا كان سيتم كتابة السمات غير المحددة بإضافة قيمة 'null' |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) سيتم تطبيقه على إحداثيات X و Y<br/>            عندما تُضاف الأشكال الهندسية إلى [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) أو عندما تُقرأ من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            القيمة الافتراضية هي [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) سيتم تطبيقه على إحداثي Z<br/>            عندما تُضاف الأشكال الهندسية إلى [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) أو عندما تُقرأ من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            القيمة الافتراضية هي [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GeoJsonOptions() {#GeoJsonOptions__1}


```
 GeoJsonOptions() 
```

إنشاء كائن جديد.

