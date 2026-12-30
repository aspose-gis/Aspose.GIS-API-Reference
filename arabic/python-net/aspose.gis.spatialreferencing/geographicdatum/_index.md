---
title: "فئة GeographicDatum"
type: docs
weight: 70
url: /ar/python-net/aspose.gis.spatialreferencing/geographicdatum/
---

**Summary:** Geographic datum relates longitude and latitude to particular place on earth.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.GeographicDatum

**Inheritance:** IdentifiableObject

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [GeographicDatum(name, ellipsoid, to_wgs_84_parameters, identifier)](#GeographicDatum_name_ellipsoid_to_wgs_84_parameters_identifier_1) | إنشاء نسخة جديدة. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| ellipsoid | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | القطعي، المستخدم في هذه النقطة لتقريب شكل الأرض. |
| epsg_code | int | r | إذا كان معرف هذا الكائن هو معرف EPSG - أرجع رمزه. وإلا - أرجع -1. |
| etrs89 [static] | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | نقطة إسناد ETRS 89. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | معرف هذا الكائن القابل للتعريف. |
| nad83 [static] | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | نقطة إسناد NAD 83. |
| الاسم | string | r | اسم هذا الكائن. |
| osgb36 [static] | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | نقطة إسناد OSGB 1936. |
| to_wgs_84_parameters | [BursaWolfParameters](/psd/python-net/aspose.gis.spatialreferencing/bursawolfparameters) | r | معلمات BursaWolfParamters التي يمكن استخدامها لتحويل الإحداثيات في هذه النقطة إلى إحداثيات في نقطة إسناد WGS84. |
| wgs72 [static] | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | نظام إسناد WGS 72. |
| wgs84 [static] | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | r | نظام إسناد WGS 84. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [is_equivalent(datum1, datum2)](#is_equivalent_datum1_datum2_1) | يحدد ما إذا كان اثنان من datum متكافئين.<br/>            تتطابق إحداثيات datum المتكافئة لنفس المكان على الأرض.<br/>            قد تكون بعض معلمات datum المتكافئة مختلفة، على سبيل المثال [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/). |
| [is_equivalent(other)](#is_equivalent_other_2) | يحدد ما إذا كان اثنان من datum متكافئين.<br/>            تتطابق إحداثيات datum المتكافئة لنفس المكان على الأرض.<br/>            قد تكون بعض معلمات datum المتكافئة مختلفة، على سبيل المثال [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/). |


### Constructor: GeographicDatum(name, ellipsoid, to_wgs_84_parameters, identifier) {#GeographicDatum_name_ellipsoid_to_wgs_84_parameters_identifier_1}


```
 GeographicDatum(name, ellipsoid, to_wgs_84_parameters, identifier) 
```

إنشاء نسخة جديدة.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم هذا datum. |
| ellipsoid | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | البيضاوي لهذا datum. لا يمكن أن يكون فارغًا. |
| to_wgs_84_parameters | [BursaWolfParameters](/psd/python-net/aspose.gis.spatialreferencing/bursawolfparameters) | المعلمات التي يمكن تمريرها إلى صيغة bursa wolf، لتحويل الإحداثيات في هذا datum إلى إحداثيات في datum WGS84.<br/>            إذا كان هذا datum قريبًا من WGS84 ولا يلزم تحويل، مرّر معلمات bursa wolf مع تعيين جميع القيم إلى 0.<br/>            إذا كان فارغًا، سيتم تعيين ToWgs84 إلى معلمات [BursaWolfParameters.is_null](/psd/python-net/aspose.gis.spatialreferencing/bursawolfparameters/). |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | معرف هذا datum. |

### Method: is_equivalent(datum1, datum2)  [static] {#is_equivalent_datum1_datum2_1}


```
 is_equivalent(datum1, datum2) 
```

يحدد ما إذا كان اثنان من datum متكافئين.<br/>            تتطابق إحداثيات datum المتكافئة لنفس المكان على الأرض.<br/>            قد تكون بعض معلمات datum المتكافئة مختلفة، على سبيل المثال [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| datum1 | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | ال datum الأول. |
| datum2 | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | ال datum الثاني. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة bool، تشير إلى ما إذا كان اثنان من datum متكافئين. |


### Method: is_equivalent(other) {#is_equivalent_other_2}


```
 is_equivalent(other) 
```

يحدد ما إذا كان اثنان من datum متكافئين.<br/>            تتطابق إحداثيات datum المتكافئة لنفس المكان على الأرض.<br/>            قد تكون بعض معلمات datum المتكافئة مختلفة، على سبيل المثال [IdentifiableObject.name](/psd/python-net/aspose.gis.spatialreferencing/identifiableobject/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| other | [GeographicDatum](/psd/python-net/aspose.gis.spatialreferencing/geographicdatum) | datum آخر. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة bool، تشير إلى ما إذا كان اثنان من datum متكافئين. |


