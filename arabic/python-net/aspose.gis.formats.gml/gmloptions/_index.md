---
title: "GmlOptions الفئة"
type: docs
weight: 20
url: /ar/python-net/aspose.gis.formats.gml/gmloptions/
---

**Summary:** Driver-specific options for GML format.

**Module:** [aspose.gis.formats.gml](/psd/python-net/aspose.gis.formats.gml/)

**Full Name:** aspose.gis.formats.gml.GmlOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [GmlOptions()](#GmlOptions__1) | إنشاء كائن جديد. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| application_namespace | string | r/w | يحدد هذا مساحة اسم مخصصة تُستخدم كمساحة اسم التطبيق لإنشاء مستند gml. |
| close_linear_ring | bool | r/w | يحدد ما إذا كان يجب إغلاق حلقة خطية غير مغلقة [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) في كل شكل. القيمة الافتراضية <see langword="false" />. |
| create_midpoints | bool | r/w | يحدد ما إذا كان يجب إضافة نقطة جديدة في الوسط لكل قطعة من الشكل. القيمة الافتراضية <see langword="false" />. |
| delete_near_points | bool | r/w | يحدد ما إذا كان يجب حذف النقاط القريبة في كل شكل. القيمة الافتراضية <see langword="false" />. |
| delete_near_points_distance | double | r/w | يحدد المسافة لـ [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/). القيمة الافتراضية <see langword="0" />. |
| linearization_tolerance | double | r/w | قيمة تسامح تُستخدم لتقويم الأشكال الهندسية المنحنية. |
| load_schemas_from_internet | bool | r/w | يحدد ما إذا كان يُسمح لـ Aspose.GIS بتحميل مخطط XML من الإنترنت.<br/>            إذا تم تعيينه إلى <see langword="false" />، فإن المخططات ذات عناوين URI المطلقة التي لا تبدأ بـ 'file://' لن يتم تحميلها.<br/>            القيمة الافتراضية هي <see langword="false" />. |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) سيتم تطبيقه على إحداثي M<br/>            عندما تُضاف الأشكال الهندسية إلى [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) أو عندما تُقرأ من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            القيمة الافتراضية هي [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| nested_properties_separator | string | r/w | يحصل أو يعيّن سلسلة تُستخدم لفصل مكونات السمات المتداخلة.<br/>            القيمة الافتراضية هي "_". |
| restore_schema | bool | r/w | يحدد ما إذا كان يُسمح لـ Aspose.GIS بتحليل السمات في ملف Gml يكون فيه مخطط XML مفقودًا أو لا يمكن تحميله.<br/>            إذا تم تعيينه إلى <see langword=\"true\" />, لا يتطلب قارئ Aspose.GIS وجود مخطط XML.<br/>            القيمة الافتراضية هي <see langword=\"false\" />. |
| schema_location | string | r/w | قائمة مفصولة بمسافات من أزواج URI. الـ URI الأول في كل زوج هو URI للمساحة الاسمية، والـ URI الثاني هو مسار إلى مخطط XML للمساحة الاسمية.<br/>            إذا تم تعيينه إلى <see langword=\"null\" />, سيحاول [GmlDriver](/psd/python-net/aspose.gis.formats.gml/gmldriver/) قراءة schemaLocation من العنصر الجذر للمستند.<br/>            القيمة الافتراضية هي <see langword=\"null\" />. |
| simplify_segments | bool | r/w | يحدد ما إذا كان سيتم حذف النقاط الواقعة على نفس القطعة في كل شكل هندسي. القيمة الافتراضية هي <see langword="false" />. |
| simplify_segments_distance | double | r/w | يحدد المسافة لـ [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/). القيمة الافتراضية هي <see langword="0" />. |
| validate_geometries_on_write | bool | r/w | يحدد ما إذا كان يجب التحقق من صحة الأشكال الهندسية عند إضافتها إلى الطبقة.<br/>            إذا تم تعيينه إلى <see langword="true" />, يتم استدعاء [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) لكل<br/>            شكل هندسي عند إضافته إلى الطبقة، وإذا فشل التحقق ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) هو <see langword="false" />)، يتم رمي [GisException](/psd/python-net/aspose.gis/gisexception/). |
| write_polygons_as_lines | bool | r/w | يحدد ما إذا كان تحويل المضلع أو المضلع المتعدد إلى خط مسار مسموحًا به. القيمة الافتراضية هي <see langword="false" />. |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) سيتم تطبيقه على إحداثيات X و Y<br/>            عندما تُضاف الأشكال الهندسية إلى [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) أو عندما تُقرأ من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            القيمة الافتراضية هي [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | A [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) سيتم تطبيقه على إحداثي Z<br/>            عندما تُضاف الأشكال الهندسية إلى [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) أو عندما تُقرأ من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/).<br/>            القيمة الافتراضية هي [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/). |


### Constructor: GmlOptions() {#GmlOptions__1}


```
 GmlOptions() 
```

إنشاء كائن جديد.

