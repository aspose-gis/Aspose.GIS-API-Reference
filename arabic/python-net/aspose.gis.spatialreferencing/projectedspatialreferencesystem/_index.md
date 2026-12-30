---
title: "فئة ProjectedSpatialReferenceSystem"
type: docs
weight: 150
url: /ar/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---

**Summary:** Projected SRS is a result of application a projection to geographic SRS.<br/>            A projected SRS can be two dimensional or three dimensional.<br/>            If projected SRS is three dimensional, then it is actually a compound SRS of two dimensional projected SRS and one dimensional vertical SRS.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.ProjectedSpatialReferenceSystem

**Inheritance:** SpatialReferenceSystem

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| angular_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | الوحدة المستخدمة للقيم الزاوية في هذا SRS وللمعلمات الزاوية في [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/).<br/>            تتطابق مع وحدة الزاوية في [ProjectedSpatialReferenceSystem.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/). |
| as_compound | [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | r | يرجع هذا SRS محولًا إلى [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/).<br/>            استخدم [SpatialReferenceSystem.is_compound](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) لمعرفة ما إذا كان التحويل ممكنًا. |
| as_geocentric | [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | r | يرجع هذا SRS محولًا إلى [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem/).<br/>            استخدم [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) لمعرفة ما إذا كان التحويل ممكنًا. |
| as_geographic | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | يرجع هذا SRS محولًا إلى [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/).<br/>            استخدم [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) لمعرفة ما إذا كان التحويل ممكنًا. |
| as_local | [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | r | يرجع هذا SRS محولًا إلى [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem/).<br/>            استخدم [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) لمعرفة ما إذا كان التحويل ممكنًا. |
| as_projected | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | أرجع هذا. |
| as_vertical | [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | r | يرجع هذا SRS محولًا إلى [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem/).<br/>            استخدم [SpatialReferenceSystem.type](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) لمعرفة ما إذا كان التحويل ممكنًا. |
| axises_order | [ProjectedAxisesOrder](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder) | r | ترتيب المحاور في هذا SRS.<br/>            إذا كان هذا SRS غير صالح وله اتجاهات محاور خاطئة، يتم إرجاع [ProjectedAxisesOrder.INVALID](/psd/python-net/aspose.gis.spatialreferencing/projectedaxisesorder/). |
| base | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | نظام الإحداثيات الجغرافي الذي تم تطبيق [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) عليه للحصول على هذا SRS. |
| dimensions_count | int | r | يعيد عدد الأبعاد في هذا SRS. بالنسبة لـ SRS المُسقَط يمكن أن يكون:<br/>            اثنان - إذا كان هذا SRS مسقّطًا فرديًا.<br/>            ثلاثة - إذا كان هذا SRS مركبًا، يتكون من SRS مسقّط أحادي الأبعاد، SRS مسقّط ثنائي الأبعاد و SRS عمودي، مما يضيف البُعد الثالث. |
| epsg_code | int | r | إذا كان معرف هذا الكائن هو معرف EPSG - أرجع رمزه. وإلا - أرجع -1. |
| etrs89 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | نظام الإسناد المكاني ETRS 89 (EPSG:4258). |
| etrs_89_lambert_azimuthal_equal_area [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | نظام الإسناد المكاني ETRS 89 / ETRS Lambert Azimuthal Equal Area (EPSG:3035). |
| etrs_89_lambert_conformal_conic [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | نظام الإسناد المكاني ETRS 89 / Lambert Conformal Conic (EPSG:3034). |
| geographic_datum | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | يعيد المرجع الجغرافي لهذا SRS. |
| has_geographic_datum | bool | r | يعيد true، لأن SRS المُسقَط دائمًا يحتوي على خط الزوال الرئيسي. |
| has_prime_meridian | bool | r | يعيد true، لأن SRS المُسقَط دائمًا يحتوي على خط الزوال الرئيسي. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | معرف هذا الكائن القابل للتعريف. |
| is_compound | bool | r | يعيد ما إذا كان هذا SRS مركبًا (اتحاد SRSين).<br/>            تُعتبر تركيبات SRS التالية في SRS المركب صالحة:<br/>            SRS جغرافي + SRS عمودي، في هذه الحالة سيكون نوع SRS المركب هو [SpatialReferenceSystemType.GEOGRAPHIC](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/).<br/>            SRS مسقّط + SRS عمودي، في هذه الحالة سيكون نوع SRS المركب هو [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/).<br/>            إذا اختلفت تركيبة SRSs، سيكون نوع SRS المركب هو [SpatialReferenceSystemType.UNKNOWN](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/). |
| is_single | bool | r | يعيد ما إذا كان هذا SRS فرديًا (ليس اتحاد SRSين). |
| is_valid | bool | r | نفس <see cref=\"M:Aspose.Gis.SpatialReferencing.SpatialReferenceSystem.Validate(string@)\" />، لكن لا تُعيد رسالة الخطأ. |
| linear_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | r | الوحدة المستخدمة للأبعاد الخطية في هذا SRS وللمعلمات الخطية لـ [ProjectedSpatialReferenceSystem.projection](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/). |
| nad83 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | نظام الإسناد المكاني NAD 83 (EPSG:4269). |
| الاسم | string | r | اسم هذا الكائن. |
| osgb36 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | نظام الإسناد المكاني OSGB 36 (EPSG:4277). |
| osgb_36_british_national_grid [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | نظام الإسناد المكاني OSGB 36 / British National Grid (EPSG:27700). |
| prime_meridian | [PrimeMeridian](/psd/python-net/aspose.gis.spatialreferencing/primemeridian) | r | يعيد خط الزوال الرئيسي لهذا SRS. |
| projection | [Projection](/psd/python-net/aspose.gis.spatialreferencing/projection) | r | الإسقاط الذي تم تطبيقه على [ProjectedSpatialReferenceSystem.base](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/) للحصول على هذا SRS. |
| type | [SpatialReferenceSystemType](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype) | r | يعيد [SpatialReferenceSystemType.PROJECTED](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtype/). |
| web_mercator [static] | [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | r | نظام الإسناد المكاني Web Mercator (EPSG:3857). |
| wgs72 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | نظام الإسناد المكاني WGS 72 (EPSG:4322). |
| wgs84 [static] | [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | r | نظام الإسناد المكاني WGS 84 (EPSG:4326). |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [create_compound(name, head, tail, identifier)](#create_compound_name_head_tail_identifier_1) | إنشاء SRS مركب. |
| [create_from_epsg(epsg)](#create_from_epsg_epsg_2) | إنشاء نظام إسناد مكاني بناءً على رمز EPSG المحدد. |
| [create_from_wkt(wkt)](#create_from_wkt_wkt_3) | ينشئ <c>SpatialReferenceSystem</c> جديدًا استنادًا إلى سلسلة WKT (النص المعروف جيدًا). |
| [create_geocentric(parameters, identifier)](#create_geocentric_parameters_identifier_4) | إنشاء SRS جيوسنتمي من معلمات مخصصة. |
| [create_geographic(parameters, identifier)](#create_geographic_parameters_identifier_5) | إنشاء SRS جغرافي من معلمات مخصصة. |
| [create_local(name, datum, unit, axises, identifier)](#create_local_name_datum_unit_axises_identifier_6) | إنشاء نظام إسناد مكاني محلي. |
| [create_projected(parameters, identifier)](#create_projected_parameters_identifier_7) | إنشاء SRS إسقاطي من معلمات مخصصة. |
| [create_transformation_to(target_srs)](#create_transformation_to_target_srs_8) | ينشئ تحويلًا من هذا <c>SpatialReferenceSystem</c> إلى <c>SpatialReferenceSystem</c> آخر. |
| [create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)](#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9) | إنشاء SRS عمودي. |
| [export_to_wkt()](#export_to_wkt__10) | يرجع تمثيل هذا SRS كسلسلة WKT.<br/>            سيتطابق سلسلة WKT الناتجة مع مواصفة OGC 01-009، عادةً ما تُسمى "WKT1". |
| [get_axis(dimension)](#get_axis_dimension_11) | احصل على [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) الذي يصف البُعد. |
| [get_unit(dimension)](#get_unit_dimension_12) | احصل على [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) للبُعد. |
| [is_equivalent(other)](#is_equivalent_other_13) | يكشف عما إذا كان هذا SRS مكافئًا لـ SRS آخر. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/). |
| [is_equivalent(srs1, srs2)](#is_equivalent_srs1_srs2_14) | يحدد ما إذا كان نظاما إسناد مكاني (SRS) متكافئين.<br/>            إحداثيات SRS المتكافئ تتطابق مع نفس الموقع على الأرض.<br/>            قد تكون بعض معلمات SRS المتكافئ مختلفة، على سبيل المثال [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/). |
| [try_create_from_epsg(epsg, value)](#try_create_from_epsg_epsg_value_15) | إنشاء نظام إسناد مكاني بناءً على رمز EPSG المحدد. |
| [try_create_from_wkt(wkt, value)](#try_create_from_wkt_wkt_value_16) | ينشئ <c>SpatialReferenceSystem</c> جديدًا استنادًا إلى سلسلة WKT (النص المعروف جيدًا). |
| [try_create_transformation_to(target_srs, value)](#try_create_transformation_to_target_srs_value_17) | ينشئ تحويلًا من هذا <c>SpatialReferenceSystem</c> إلى <c>SpatialReferenceSystem</c> آخر. |
| [validate(error_message)](#validate_error_message_18) | تحديد ما إذا كان هذا SRS صالحًا. |


### Method: create_compound(name, head, tail, identifier)  [static] {#create_compound_name_head_tail_identifier_1}


```
 create_compound(name, head, tail, identifier) 
```

إنشاء SRS مركب.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم SRS الجديد. |
| head | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS الرأس لـ SRS الجديد. |
| tail | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | SRS الذيل لـ SRS الجديد. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | المعرّف الذي سيُرفق بـ SRS. إرفاق معرّف لن يغيّر معلمات SRS الأخرى.<br/>            الأمر متروك لك لضمان اتساق المعرف ومعلمات SRS. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [CompoundSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/compoundspatialreferencesystem) | SRS مركب جديد. |


### Method: create_from_epsg(epsg)  [static] {#create_from_epsg_epsg_2}


```
 create_from_epsg(epsg) 
```

إنشاء نظام إسناد مكاني بناءً على رمز EPSG المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| epsg | int | رمز EPSG لنظام الإسناد المكاني. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | نظام إسناد مكاني جديد بالرمز EPSG المحدد. |


### Method: create_from_wkt(wkt)  [static] {#create_from_wkt_wkt_3}


```
 create_from_wkt(wkt) 
```

ينشئ <c>SpatialReferenceSystem</c> جديدًا استنادًا إلى سلسلة WKT (النص المعروف جيدًا).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| wkt | string | سلسلة WKT. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | جديد <c>SpatialReferenceSystem</c>. |


### Method: create_geocentric(parameters, identifier)  [static] {#create_geocentric_parameters_identifier_4}


```
 create_geocentric(parameters, identifier) 
```

إنشاء SRS جيوسنتمي من معلمات مخصصة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| parameters | [GeocentricSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystemparameters) | معلمات لإنشاء منه. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | المعرّف الذي سيُرفق بـ SRS. إرفاق معرّف لن يغيّر معلمات SRS الأخرى.<br/>            الأمر متروك لك لضمان اتساق المعرف ومعلمات SRS. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [GeocentricSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geocentricspatialreferencesystem) | SRS جيوسنتمي جديد. |


### Method: create_geographic(parameters, identifier)  [static] {#create_geographic_parameters_identifier_5}


```
 create_geographic(parameters, identifier) 
```

إنشاء SRS جغرافي من معلمات مخصصة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| parameters | [GeographicSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystemparameters) | معلمات لإنشاء منه. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | المعرّف الذي سيُرفق بـ SRS. إرفاق معرّف لن يغيّر معلمات SRS الأخرى.<br/>            الأمر متروك لك لضمان اتساق المعرف ومعلمات SRS. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [GeographicSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/geographicspatialreferencesystem) | نظام إسناد جغرافي جديد. |


### Method: create_local(name, datum, unit, axises, identifier)  [static] {#create_local_name_datum_unit_axises_identifier_6}


```
 create_local(name, datum, unit, axises, identifier) 
```

إنشاء نظام إسناد مكاني محلي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم نظام الإسناد المكاني. |
| datum | [LocalDatum](/psd/python-net/aspose.gis.spatialreferencing/localdatum) | Datum المستخدم في نظام الإسناد. |
| unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | الوحدة المستخدمة في نظام الإسناد. |
| المحاور | System.Collections.Generic.ICollection<Axis> | المحاور المستخدمة في نظام الإسناد. يجب ألا تكون فارغة |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | المعرّف الذي سيُرفق بـ SRS. إرفاق معرّف لن يغيّر معلمات SRS الأخرى.<br/>            الأمر متروك لك لضمان اتساق المعرف ومعلمات SRS. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [LocalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/localspatialreferencesystem) | نظام إسناد مكاني محلي جديد. |


### Method: create_projected(parameters, identifier)  [static] {#create_projected_parameters_identifier_7}


```
 create_projected(parameters, identifier) 
```

إنشاء SRS إسقاطي من معلمات مخصصة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| parameters | [ProjectedSpatialReferenceSystemParameters](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters) | معلمات لإنشاء منه. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | المعرّف الذي سيُرفق بـ SRS. إرفاق معرّف لن يغيّر معلمات SRS الأخرى.<br/>            الأمر متروك لك لضمان اتساق المعرف ومعلمات SRS. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [ProjectedSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/projectedspatialreferencesystem) | نظام إسناد إسقاطي جديد. |


### Method: create_transformation_to(target_srs) {#create_transformation_to_target_srs_8}


```
 create_transformation_to(target_srs) 
```

ينشئ تحويلًا من هذا <c>SpatialReferenceSystem</c> إلى <c>SpatialReferenceSystem</c> آخر.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | آخر <c>SpatialReferenceSystem</c>. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [SpatialReferenceSystemTransformation](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | تحويل من هذا <c>SpatialReferenceSystem</c> إلى آخر <c>SpatialReferenceSystem</c>. |


### Method: create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier)  [static] {#create_vertical_name_vertical_datum_vertical_unit_vertical_axis_identifier_9}


```
 create_vertical(name, vertical_datum, vertical_unit, vertical_axis, identifier) 
```

إنشاء SRS عمودي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم نظام الإسناد. إذا كان <see langword=\"null\" />. |
| vertical_datum | [VerticalDatum](/psd/python-net/aspose.gis.spatialreferencing/verticaldatum) | Datum المستخدم في نظام الإسناد. |
| vertical_unit | [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | الوحدة المستخدمة في نظام الإسناد. إذا كان <see langword=\"null\" />, سيتم استخدام [Unit.meter](/psd/python-net/aspose.gis.spatialreferencing/unit/). |
| vertical_axis | [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | محور باتجاه \"أعلى\" أو \"أسفل\"، يُستخدم في نظام الإسناد. إذا كان <see langword=\"null\" />, سيتم استخدام محور باتجاه الأعلى. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | المعرّف الذي سيُرفق بـ SRS. إرفاق معرّف لن يغيّر معلمات SRS الأخرى.<br/>            الأمر متروك لك لضمان اتساق المعرف ومعلمات SRS. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [VerticalSpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/verticalspatialreferencesystem) | نظام إسناد عمودي جديد. |


### Method: export_to_wkt() {#export_to_wkt__10}


```
 export_to_wkt() 
```

يرجع تمثيل هذا SRS كسلسلة WKT.<br/>            سيتطابق سلسلة WKT الناتجة مع مواصفة OGC 01-009، عادةً ما تُسمى "WKT1".

**Returns**

| نوع | الوصف |
| :- | :- |
| string | تمثيل WKT لهذا نظام الإسناد. |


### Method: get_axis(dimension) {#get_axis_dimension_11}


```
 get_axis(dimension) 
```

احصل على [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis/) الذي يصف البُعد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| البُعد | int | عدد الأبعاد. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [Axis](/psd/python-net/aspose.gis.spatialreferencing/axis) | محور يصف البُعد. |


### Method: get_unit(dimension) {#get_unit_dimension_12}


```
 get_unit(dimension) 
```

احصل على [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit/) للبُعد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| البُعد | int | عدد الأبعاد. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [Unit](/psd/python-net/aspose.gis.spatialreferencing/unit) | وحدة البُعد. |


### Method: is_equivalent(other) {#is_equivalent_other_13}


```
 is_equivalent(other) 
```

يكشف عما إذا كان هذا SRS مكافئًا لـ SRS آخر. [SpatialReferenceSystem.is_equivalent(srs1, srs2)](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| other | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | نظام إسناد آخر. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة منطقية، تشير إلى ما إذا كان هذا نظام الإسناد مكافئًا لنظام إسناد آخر. |


### Method: is_equivalent(srs1, srs2)  [static] {#is_equivalent_srs1_srs2_14}


```
 is_equivalent(srs1, srs2) 
```

يحدد ما إذا كان نظاما إسناد مكاني (SRS) متكافئين.<br/>            إحداثيات SRS المتكافئ تتطابق مع نفس الموقع على الأرض.<br/>            قد تكون بعض معلمات SRS المتكافئ مختلفة، على سبيل المثال [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| srs1 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | نظام الإسناد الأول. |
| srs2 | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | نظام الإسناد الثاني. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة منطقية، تشير إلى ما إذا كان نظاما الإسناد متكافئين. |


### Method: try_create_from_epsg(epsg, value)  [static] {#try_create_from_epsg_epsg_value_15}


```
 try_create_from_epsg(epsg, value) 
```

إنشاء نظام إسناد مكاني بناءً على رمز EPSG المحدد.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| epsg | int | رمز EPSG لنظام الإسناد المكاني. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | عند إرجاع هذه الطريقة <see langword="true" />، يحتوي على نظام إسناد مكاني (SRS) بالرمز EPSG المحدد؛ وإلا،<br/>            يحتوي على <see langword="null" />. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | <see langword="true" /> إذا كان رمز EPSG المحدد معروفًا وتم إنشاء SRS؛ <see langword="false" /> وإلا. |


### Method: try_create_from_wkt(wkt, value)  [static] {#try_create_from_wkt_wkt_value_16}


```
 try_create_from_wkt(wkt, value) 
```

ينشئ <c>SpatialReferenceSystem</c> جديدًا استنادًا إلى سلسلة WKT (النص المعروف جيدًا).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| wkt | string | سلسلة WKT. |
| value | [SpatialReferenceSystem[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | عند إرجاع هذه الطريقة <see langword="true" />، يحتوي على SRS تم إنشاؤه من WKT؛ وإلا،<br/>            يحتوي على <see langword="null" />. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | <see langword="true" /> إذا تم إنشاء SRS بنجاح؛ <see langword="false" /> وإلا. |


### Method: try_create_transformation_to(target_srs, value) {#try_create_transformation_to_target_srs_value_17}


```
 try_create_transformation_to(target_srs, value) 
```

ينشئ تحويلًا من هذا <c>SpatialReferenceSystem</c> إلى <c>SpatialReferenceSystem</c> آخر.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| target_srs | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem) | آخر <c>SpatialReferenceSystem</c>. |
| value | [SpatialReferenceSystemTransformation[]](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation) | عند إرجاع هذه الطريقة <see langword="true" />، يحتوي على تحويل؛ وإلا، يحتوي على <see langword="null" />. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | تحويل من هذا <c>SpatialReferenceSystem</c> إلى آخر <c>SpatialReferenceSystem</c>. |


### Method: validate(error_message) {#validate_error_message_18}


```
 validate(error_message) 
```

تحديد ما إذا كان هذا SRS صالحًا.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| رسالة الخطأ | سلسلة | إذا أعادت الطريقة <see langword="false" />، فهذا هو وصف عدم الصلاحية. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | <see langword="true" /> إذا كان SRS صالحًا، <see langword="false" /> وإلا. |


