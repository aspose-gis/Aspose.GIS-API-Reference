---
title: "فئة KmlLayer"
type: docs
weight: 140
url: /ar/python-net/aspose.gis.formats.kml/kmllayer/
---

**Summary:** Represents a Kml layer with non-destructive behavior that supports read and writing of features and attributes at one time.<br/>            A Kml layer is a collection of geographic features, stored in a file.

**Module:** [aspose.gis.formats.kml](/psd/python-net/aspose.gis.formats.kml/)

**Full Name:** aspose.gis.formats.kml.KmlLayer

**Inheritance:** VectorLayer

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| attributes | [BaseFeatureAttributeCollection](/psd/python-net/aspose.gis/basefeatureattributecollection) | r | يحصل على مجموعة السمات المخصصة للميزات في هذا [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |
| العدد | int | r | يحصل على عدد الميزات في هذه الطبقة. |
| driver | [Driver](/psd/python-net/aspose.gis/driver) | r | يحصل على [KmlLayer.driver](/psd/python-net/aspose.gis.formats.kml/kmllayer/) الذي أنشأ هذه الطبقة. |
| features | [Feature[]](/psd/python-net/aspose.gis/feature) | r | يحصل على قائمة الميزات. |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype/) | r | يحصل على نوع الهندسة للطبقة. |
| ground_overlay_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlGroundOverlayInfo> | r | قائمة KmlGroundOverlayInfo من عقد GroundOverlay |
| network_link_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlNetworkLinkInfo> | r | قائمة KmlNetworkLinkInfo من عقد NetworkLink |
| region_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlRegionInfo> | r | قائمة KmlRegionInfo من عقد Region |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r | احصل على نظام الإحداثيات المرجعي لهذه الطبقة. بالنسبة إلى KML يكون دائمًا WGS84. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add(feature)](#add_feature_1) | يضيف ميزة جديدة إلى الطبقة، إذا كان مدعومًا من قبل [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)'s [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/). |
| [add(feature, style)](#add_feature_style_2) | يضيف ميزة جديدة بالأسلوب المحدد إلى الطبقة، إذا كان مدعومًا من قبل [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)'s [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/). |
| [as_in_memory()](#as_in_memory__3) | إنشاء نسخة طبقة بصيغة InMemory. |
| [construct_feature()](#construct_feature__4) | ينشئ (ولكن لا يضيف إلى الطبقة) ميزة جديدة بالسمات المطابقة لمجموعة سمات هذه الطبقة.<br/>            عند الانتهاء من تعيين البيانات للميزة، استخدم [VectorLayer.add(feature)](/psd/python-net/aspose.gis/vectorlayer/) لإضافة الميزة إلى الطبقة. |
| [convert(source_path, source_driver, destination_path, destination_driver)](#convert_source_path_source_driver_destination_path_destination_driver_5) | تحويل طبقة إلى تنسيق مختلف. |
| [convert(source_path, source_driver, destination_path, destination_driver)](#convert_source_path_source_driver_destination_path_destination_driver_6) | تحويل طبقة إلى تنسيق مختلف. |
| [convert(source_path, source_driver, destination_path, destination_driver, options)](#convert_source_path_source_driver_destination_path_destination_driver_options_7) | تحويل طبقة إلى تنسيق مختلف. |
| [convert(source_path, source_driver, destination_path, destination_driver, options)](#convert_source_path_source_driver_destination_path_destination_driver_options_8) | تحويل طبقة إلى تنسيق مختلف. |
| [copy_attributes(features_sequence)](#copy_attributes_features_sequence_9) | ينسخ سمات [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) الأخرى إلى هذه. |
| [copy_attributes(features_sequence, converter)](#copy_attributes_features_sequence_converter_10) | ينسخ سمات [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) الأخرى إلى هذه. |
| [create(path, driver)](#create_path_driver_11) | ينشئ الطبقة ويفتحها لإضافة ميزات جديدة. |
| [create(path, driver)](#create_path_driver_12) | ينشئ الطبقة ويفتحها لإضافة ميزات جديدة. |
| [create(path, driver, options)](#create_path_driver_options_13) | ينشئ الطبقة ويفتحها لإضافة ميزات جديدة. |
| [create(path, driver, options)](#create_path_driver_options_14) | ينشئ الطبقة ويفتحها لإضافة ميزات جديدة. |
| [create(path, driver, options, spatial_reference_system)](#create_path_driver_options_spatial_reference_system_15) | ينشئ الطبقة ويفتحها للإلحاق. |
| [create(path, driver, options, spatial_reference_system)](#create_path_driver_options_spatial_reference_system_16) | ينشئ الطبقة ويفتحها للإلحاق. |
| [create(path, driver, spatial_reference_system)](#create_path_driver_spatial_reference_system_17) | ينشئ الطبقة ويفتحها للإلحاق. |
| [create(path, driver, spatial_reference_system)](#create_path_driver_spatial_reference_system_18) | ينشئ الطبقة ويفتحها للإلحاق. |
| [get_extent()](#get_extent__19) | يحصل على الامتداد المكاني لهذه الطبقة. |
| [intersection_by_geometry(layer)](#intersection_by_geometry_layer_20) | تقاطع طبقة مع الطبقة الحالية باستخدام الهندسة. |
| [join(layer, options)](#join_layer_options_21) | ينضم طبقة إلى الطبقة الحالية. |
| [join_by_geometry(layer, options)](#join_by_geometry_layer_options_22) | ينضم طبقة إلى الطبقة الحالية باستخدام الهندسة. |
| [nearest_to(point)](#nearest_to_point_23) | يحصل على أقرب عنصر إلى النقطة المقدمة. |
| [nearest_to(x, y)](#nearest_to_x_y_24) | يحصل على أقرب عنصر إلى الإحداثي المقدم. |
| [open(path, driver)](#open_path_driver_25) | افتح الطبقة للقراءة. |
| [open(path, driver)](#open_path_driver_26) | افتح الطبقة للقراءة. |
| [open(path, driver, options)](#open_path_driver_options_27) | افتح الطبقة للقراءة. |
| [open(path, driver, options)](#open_path_driver_options_28) | افتح الطبقة للقراءة. |
| [remove_at(index)](#remove_at_index_29) | إزالة [Feature](/psd/python-net/aspose.gis/feature/) عند الفهرس المحدد. |
| [replace_at(index, feature)](#replace_at_index_feature_30) | استبدال [Feature](/psd/python-net/aspose.gis/feature/) عند الفهرس المحدد. |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_31) | يحفظ تسلسل العناصر إلى الطبقة. |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_32) | يحفظ تسلسل العناصر إلى الطبقة. |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_33) | يحفظ تسلسل العناصر إلى الطبقة. |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_34) | يحفظ تسلسل العناصر إلى الطبقة. |
| [split_to()](#split_to__35) | تقسيم العناصر حسب نوع الهندسة. |
| [use_attributes_index(index_path, attribute_name, force_rebuild)](#use_attributes_index_index_path_attribute_name_force_rebuild_36) | يقوم بتحميل فهرس السمات لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس. |
| [use_attributes_index(index_path, attribute_name, force_rebuild)](#use_attributes_index_index_path_attribute_name_force_rebuild_37) | يقوم بتحميل فهرس السمات لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس. |
| [use_spatial_index(index_path, force_rebuild)](#use_spatial_index_index_path_force_rebuild_38) | يقوم بتحميل الفهرس المكاني لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            و Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس. |
| [use_spatial_index(index_path, force_rebuild)](#use_spatial_index_index_path_force_rebuild_39) | يقوم بتحميل الفهرس المكاني لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            و Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس. |
| [where_equal(attribute_name, value)](#where_equal_attribute_name_value_40) | يختار العناصر التي تكون قيمة السمة لها مساوية للقيمة المقدمة. |
| [where_greater(attribute_name, value)](#where_greater_attribute_name_value_41) | يختار العناصر التي تكون قيمة السمة لها أكبر من القيمة المقدمة. |
| [where_greater_or_equal(attribute_name, value)](#where_greater_or_equal_attribute_name_value_42) | يختار العناصر التي تكون قيمة السمة لها أكبر أو مساوية للقيمة المقدمة. |
| [where_intersects(extent)](#where_intersects_extent_43) | يقوم بترشيح العناصر بناءً على الامتداد. |
| [where_intersects(geometry)](#where_intersects_geometry_44) | يقوم بترشيح العناصر بناءً على الهندسة المقدمة. |
| [where_intersects(sequence)](#where_intersects_sequence_45) | يقوم بترشيح العناصر بناءً على اتحاد جميع الهندسات في تسلسل العناصر الأخرى. |
| [where_not_equal(attribute_name, value)](#where_not_equal_attribute_name_value_46) | يختار العناصر التي تكون قيمة السمة لها غير مساوية للقيمة المقدمة. |
| [where_not_null(attribute_name)](#where_not_null_attribute_name_47) | يختار العناصر التي تكون السمة غير مساوية لـ null. |
| [where_null(attribute_name)](#where_null_attribute_name_48) | يختار العناصر التي تكون السمة مساوية لـ null. |
| [where_set(attribute_name)](#where_set_attribute_name_49) | يختار المعالم التي تم تعيين السمة لها. |
| [where_smaller(attribute_name, value)](#where_smaller_attribute_name_value_50) | يختار المعالم التي تكون قيمة السمة أصغر من القيمة المقدمة. |
| [where_smaller_or_equal(attribute_name, value)](#where_smaller_or_equal_attribute_name_value_51) | يختار المعالم التي تكون قيمة السمة أصغر أو مساوية للقيمة المقدمة. |
| [where_unset(attribute_name)](#where_unset_attribute_name_52) | يختار المعالم التي لم يتم تعيين السمة المحددة لها. |


### Method: add(feature) {#add_feature_1}


```
 add(feature) 
```

يضيف ميزة جديدة إلى الطبقة، إذا كان مدعومًا من قبل [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)'s [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | العنصر المراد إضافته. |

### Method: add(feature, style) {#add_feature_style_2}


```
 add(feature, style) 
```

يضيف ميزة جديدة بالأسلوب المحدد إلى الطبقة، إذا كان مدعومًا من قبل [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/)'s [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | العنصر المراد إضافته. |
| style | [IFeatureStyle](/psd/python-net/aspose.gis/ifeaturestyle) | نمط العنصر. استخدم <see langword="null" /> للإشارة إلى عدم وجود نمط. |

### Method: as_in_memory() {#as_in_memory__3}


```
 as_in_memory() 
```

إنشاء نسخة طبقة بصيغة InMemory.

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | الطبقة InMemory. |


### Method: construct_feature() {#construct_feature__4}


```
 construct_feature() 
```

ينشئ (ولكن لا يضيف إلى الطبقة) ميزة جديدة بالسمات المطابقة لمجموعة سمات هذه الطبقة.<br/>            عند الانتهاء من تعيين البيانات للميزة، استخدم [VectorLayer.add(feature)](/psd/python-net/aspose.gis/vectorlayer/) لإضافة الميزة إلى الطبقة.

**Returns**

| نوع | الوصف |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | عنصر جديد. |


### Method: convert(source_path, source_driver, destination_path, destination_driver)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_5}


```
 convert(source_path, source_driver, destination_path, destination_driver) 
```

تحويل طبقة إلى تنسيق مختلف.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| source_path | string | المسار إلى الطبقة التي سيتم تحويلها. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة المصدر. |
| destination_path | string | المسار إلى الطبقة التي سيتم إنشاؤها نتيجةً للتحويل. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة الوجهة. |

### Method: convert(source_path, source_driver, destination_path, destination_driver)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_6}


```
 convert(source_path, source_driver, destination_path, destination_driver) 
```

تحويل طبقة إلى تنسيق مختلف.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| source_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الطبقة التي سيتم تحويلها. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة المصدر. |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الطبقة التي سيتم إنشاؤها نتيجةً للتحويل. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة الوجهة. |

### Method: convert(source_path, source_driver, destination_path, destination_driver, options)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_options_7}


```
 convert(source_path, source_driver, destination_path, destination_driver, options) 
```

تحويل طبقة إلى تنسيق مختلف.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| source_path | string | المسار إلى الطبقة التي سيتم تحويلها. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة المصدر. |
| destination_path | string | المسار إلى الطبقة التي سيتم إنشاؤها نتيجةً للتحويل. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة الوجهة. |
| options | [ConversionOptions](/psd/python-net/aspose.gis/conversionoptions) | خيارات إجراء التحويل. |

### Method: convert(source_path, source_driver, destination_path, destination_driver, options)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_options_8}


```
 convert(source_path, source_driver, destination_path, destination_driver, options) 
```

تحويل طبقة إلى تنسيق مختلف.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| source_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الطبقة التي سيتم تحويلها. |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة المصدر. |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الطبقة التي سيتم إنشاؤها نتيجةً للتحويل. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل التنسيق للطبقة الوجهة. |
| options | [ConversionOptions](/psd/python-net/aspose.gis/conversionoptions) | خيارات إجراء التحويل. |

### Method: copy_attributes(features_sequence) {#copy_attributes_features_sequence_9}


```
 copy_attributes(features_sequence) 
```

ينسخ سمات [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) الأخرى إلى هذه.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل المعالم لنسخ السمات منه. |

### Method: copy_attributes(features_sequence, converter) {#copy_attributes_features_sequence_converter_10}


```
 copy_attributes(features_sequence, converter) 
```

ينسخ سمات [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) الأخرى إلى هذه.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل المعالم لنسخ السمات منه. |
| converter | [IAttributesConverter](/psd/python-net/aspose.gis/iattributesconverter) | مثال على كائن مخصص [IAttributesConverter](/psd/python-net/aspose.gis/iattributesconverter/) سيعالج السمات واحدةً تلو الأخرى. |

### Method: create(path, driver)  [static] {#create_path_driver_11}


```
 create(path, driver) 
```

ينشئ الطبقة ويفتحها لإضافة ميزات جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للكتابة فقط. |


### Method: create(path, driver)  [static] {#create_path_driver_12}


```
 create(path, driver) 
```

ينشئ الطبقة ويفتحها لإضافة ميزات جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للكتابة فقط. |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_13}


```
 create(path, driver, options) 
```

ينشئ الطبقة ويفتحها لإضافة ميزات جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | خيارات خاصة بالسائق. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للكتابة فقط. |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_14}


```
 create(path, driver, options) 
```

ينشئ الطبقة ويفتحها لإضافة ميزات جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | خيارات خاصة بالسائق. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للكتابة فقط. |


### Method: create(path, driver, options, spatial_reference_system)  [static] {#create_path_driver_options_spatial_reference_system_15}


```
 create(path, driver, options, spatial_reference_system) 
```

ينشئ الطبقة ويفتحها للإلحاق.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | خيارات خاصة بالسائق. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | نظام الإحداثيات المكانية. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | كائن من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: create(path, driver, options, spatial_reference_system)  [static] {#create_path_driver_options_spatial_reference_system_16}


```
 create(path, driver, options, spatial_reference_system) 
```

ينشئ الطبقة ويفتحها للإلحاق.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | خيارات خاصة بالسائق. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | نظام الإحداثيات المكانية. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | كائن من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: create(path, driver, spatial_reference_system)  [static] {#create_path_driver_spatial_reference_system_17}


```
 create(path, driver, spatial_reference_system) 
```

ينشئ الطبقة ويفتحها للإلحاق.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | نظام الإحداثيات المكانية. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | كائن من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: create(path, driver, spatial_reference_system)  [static] {#create_path_driver_spatial_reference_system_18}


```
 create(path, driver, spatial_reference_system) 
```

ينشئ الطبقة ويفتحها للإلحاق.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | نظام الإحداثيات المكانية. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | كائن من [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/). |


### Method: get_extent() {#get_extent__19}


```
 get_extent() 
```

يحصل على الامتداد المكاني لهذه الطبقة.

**Returns**

| نوع | الوصف |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | امتداد مكاني لهذه الطبقة. |


### Method: intersection_by_geometry(layer) {#intersection_by_geometry_layer_20}


```
 intersection_by_geometry(layer) 
```

تقاطع طبقة مع الطبقة الحالية باستخدام الهندسة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للتقاطع. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة جديدة نتيجة تقاطع طبقتين. |


### Method: join(layer, options) {#join_layer_options_21}


```
 join(layer, options) 
```

ينضم طبقة إلى الطبقة الحالية.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للدمج. |
| options | [JoinOptions](/psd/python-net/aspose.gis.relationship.joins/joinoptions/) | معلمات الدمج. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة جديدة نتيجة دمج طبقتين. |


### Method: join_by_geometry(layer, options) {#join_by_geometry_layer_options_22}


```
 join_by_geometry(layer, options) 
```

ينضم طبقة إلى الطبقة الحالية باستخدام الهندسة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للدمج. |
| options | [JoinByGeometryOptions](/psd/python-net/aspose.gis.relationship.joins/joinbygeometryoptions/) | معلمات الدمج. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة جديدة نتيجة دمج طبقتين. |


### Method: nearest_to(point) {#nearest_to_point_23}


```
 nearest_to(point) 
```

يحصل على أقرب عنصر إلى النقطة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) | النقطة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | أقرب ميزة إلى النقطة المقدمة. |


### Method: nearest_to(x, y) {#nearest_to_x_y_24}


```
 nearest_to(x, y) 
```

يحصل على أقرب عنصر إلى الإحداثي المقدم.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| x | double | X للإحداثي. |
| y | double | Y للإحداثي. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | أقرب ميزة إلى الإحداثي المقدم. |


### Method: open(path, driver)  [static] {#open_path_driver_25}


```
 open(path, driver) 
```

افتح الطبقة للقراءة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للقراءة فقط. |


### Method: open(path, driver)  [static] {#open_path_driver_26}


```
 open(path, driver) 
```

افتح الطبقة للقراءة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للقراءة فقط. |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_27}


```
 open(path, driver, options) 
```

افتح الطبقة للقراءة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | string | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | خيارات خاصة بالسائق. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للقراءة فقط. |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_28}


```
 open(path, driver, options) 
```

افتح الطبقة للقراءة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى الملف. |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | المشغل للاستخدام. |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | خيارات خاصة بالسائق. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | طبقة للقراءة فقط. |


### Method: remove_at(index) {#remove_at_index_29}


```
 remove_at(index) 
```

إزالة [Feature](/psd/python-net/aspose.gis/feature/) عند الفهرس المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| index | int | فهرس الميزة. |

### Method: replace_at(index, feature) {#replace_at_index_feature_30}


```
 replace_at(index, feature) 
```

استبدال [Feature](/psd/python-net/aspose.gis/feature/) عند الفهرس المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| index | int | فهرس الميزة. |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | الميزة التي سيتم تعيينها. |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_31}


```
 save_to(destination_path, destination_driver) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | string | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_32}


```
 save_to(destination_path, destination_driver) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_33}


```
 save_to(destination_path, destination_driver, options) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | string | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | خيارات عملية الحفظ. |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_34}


```
 save_to(destination_path, destination_driver, options) 
```

يحفظ تسلسل العناصر إلى الطبقة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى طبقة الإخراج. |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | برنامج تشغيل الصيغة لطبقة الإخراج. |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | خيارات عملية الحفظ. |

### Method: split_to() {#split_to__35}


```
 split_to() 
```

تقسيم العناصر حسب نوع الهندسة.

**Returns**

| نوع | الوصف |
| :- | :- |
| [VectorLayer[]](/psd/python-net/aspose.gis/vectorlayer) | طبقات ذات نفس نوع الهندسة. |


### Method: use_attributes_index(index_path, attribute_name, force_rebuild) {#use_attributes_index_index_path_attribute_name_force_rebuild_36}


```
 use_attributes_index(index_path, attribute_name, force_rebuild) 
```

يقوم بتحميل فهرس السمات لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| index_path | string | المسار إلى ملف الفهرس. |
| attribute_name | string | اسم السمة التي يُبنى الفهرس عليها. |
| force_rebuild | bool | ما إذا كان يجب إعادة إنشاء الفهرس حتى إذا كان موجودًا بالفعل. |

### Method: use_attributes_index(index_path, attribute_name, force_rebuild) {#use_attributes_index_index_path_attribute_name_force_rebuild_37}


```
 use_attributes_index(index_path, attribute_name, force_rebuild) 
```

يقوم بتحميل فهرس السمات لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| index_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى ملف الفهرس. |
| attribute_name | string | اسم السمة التي يُبنى الفهرس عليها. |
| force_rebuild | bool | ما إذا كان يجب إعادة إنشاء الفهرس حتى إذا كان موجودًا بالفعل. |

### Method: use_spatial_index(index_path, force_rebuild) {#use_spatial_index_index_path_force_rebuild_38}


```
 use_spatial_index(index_path, force_rebuild) 
```

يقوم بتحميل الفهرس المكاني لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            و Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| index_path | string | المسار إلى ملف الفهرس. |
| force_rebuild | bool | ما إذا كان يجب إعادة إنشاء الفهرس حتى إذا كان موجودًا بالفعل. |

### Method: use_spatial_index(index_path, force_rebuild) {#use_spatial_index_index_path_force_rebuild_39}


```
 use_spatial_index(index_path, force_rebuild) 
```

يقوم بتحميل الفهرس المكاني لتسريع الترشيح حسب قيمة السمات في طرق الترشيح مثل Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            و Aspose.Gis.VectorLayer.NearestTo(float,float).<br/>            إذا لم يكن الفهرس موجودًا، يتم إنشاؤه أولاً. استخدم <paramref name="forceRebuild" /> لإجبار إعادة إنشاء الفهرس.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| index_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | المسار إلى ملف الفهرس. |
| force_rebuild | bool | ما إذا كان يجب إعادة إنشاء الفهرس حتى إذا كان موجودًا بالفعل. |

### Method: where_equal(attribute_name, value) {#where_equal_attribute_name_value_40}


```
 where_equal(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة مساوية للقيمة المقدمة. |


### Method: where_greater(attribute_name, value) {#where_greater_attribute_name_value_41}


```
 where_greater(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها أكبر من القيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة أكبر من القيمة المقدمة. |


### Method: where_greater_or_equal(attribute_name, value) {#where_greater_or_equal_attribute_name_value_42}


```
 where_greater_or_equal(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها أكبر أو مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة أكبر أو مساوية للقيمة المقدمة. |


### Method: where_intersects(extent) {#where_intersects_extent_43}


```
 where_intersects(extent) 
```

يقوم بترشيح العناصر بناءً على الامتداد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | نطاق الفلترة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات تتقاطع مع الهندسة المقدمة. |


### Method: where_intersects(geometry) {#where_intersects_geometry_44}


```
 where_intersects(geometry) 
```

يقوم بترشيح العناصر بناءً على الهندسة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | هندسة الفلترة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات تتقاطع مع الهندسة المقدمة. |


### Method: where_intersects(sequence) {#where_intersects_sequence_45}


```
 where_intersects(sequence) 
```

يقوم بترشيح العناصر بناءً على اتحاد جميع الهندسات في تسلسل العناصر الأخرى.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | تسلسل الميزات الأخرى. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات تتقاطع مع اتحاد جميع الهندسات في تسلسل الميزات الأخرى. |


### Method: where_not_equal(attribute_name, value) {#where_not_equal_attribute_name_value_46}


```
 where_not_equal(attribute_name, value) 
```

يختار العناصر التي تكون قيمة السمة لها غير مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | ميزات ذات قيمة السمة غير مساوية للقيمة المقدمة. |


### Method: where_not_null(attribute_name) {#where_not_null_attribute_name_47}


```
 where_not_null(attribute_name) 
```

يختار العناصر التي تكون السمة غير مساوية لـ null.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية غير مساوية لـ null. |


### Method: where_null(attribute_name) {#where_null_attribute_name_48}


```
 where_null(attribute_name) 
```

يختار العناصر التي تكون السمة مساوية لـ null.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية مساوية لـ null. |


### Method: where_set(attribute_name) {#where_set_attribute_name_49}


```
 where_set(attribute_name) 
```

يختار المعالم التي تم تعيين السمة لها.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية المحددة. |


### Method: where_smaller(attribute_name, value) {#where_smaller_attribute_name_value_50}


```
 where_smaller(attribute_name, value) 
```

يختار المعالم التي تكون قيمة السمة أصغر من القيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات التي تكون قيمة الخاصية فيها أصغر من القيمة المقدمة. |


### Method: where_smaller_or_equal(attribute_name, value) {#where_smaller_or_equal_attribute_name_value_51}


```
 where_smaller_or_equal(attribute_name, value) 
```

يختار المعالم التي تكون قيمة السمة أصغر أو مساوية للقيمة المقدمة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |
| القيمة | كائن | القيمة للمقارنة معها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات التي تكون قيمة الخاصية فيها أصغر أو مساوية للقيمة المقدمة. |


### Method: where_unset(attribute_name) {#where_unset_attribute_name_52}


```
 where_unset(attribute_name) 
```

يختار المعالم التي لم يتم تعيين السمة المحددة لها.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| attribute_name | string | السمة التي يتم الفلترة بناءً عليها. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | الميزات ذات قيمة الخاصية غير مضبوطة. |


