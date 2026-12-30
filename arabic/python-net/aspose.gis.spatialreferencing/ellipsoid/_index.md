---
title: "فئة القطع الناقص"
type: docs
weight: 40
url: /ar/python-net/aspose.gis.spatialreferencing/ellipsoid/
---

**Summary:** Ellipsoid represents an ellipsoid, which approximates earth.

**Module:** [aspose.gis.spatialreferencing](/psd/python-net/aspose.gis.spatialreferencing/)

**Full Name:** aspose.gis.spatialreferencing.Ellipsoid

**Inheritance:** IdentifiableObject

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [Ellipsoid(name, semi_major_axis, inverse_flattening, identifier)](#Ellipsoid_name_semi_major_axis_inverse_flattening_identifier_1) | ينشئ قطعًا ناقصًا جديدًا. |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| airy [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | القطع الناقص Airy. |
| epsg_code | int | r | إذا كان معرف هذا الكائن هو معرف EPSG - أرجع رمزه. وإلا - أرجع -1. |
| grs80 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | القطع الناقص GRS 1980. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | r | معرف هذا الكائن القابل للتعريف. |
| inverse_flattening | double | r | العكس للانبساط للقطع الناقص. 0 إذا كان هذا كرةً. |
| is_sphere | bool | r | يكشف ما إذا كان هذا القطع الناقص كرةً. |
| is_valid | bool | r | يكشف ما إذا كان القطع الناقص صالحًا: نصف المحور الرئيسي أكبر من 0 والانعكاس للانبساط إيجابي أو يساوي 0. |
| الاسم | string | r | اسم هذا الكائن. |
| semi_major_axis | double | r | نصف المحور الرئيسي للقطع الناقص. |
| semi_minor_axis | double | r | المحور الصغري للقطعي. يساوي المحور الأكبر إذا كان هذا كرة. |
| wgs72 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | القطعي WGS 72. |
| wgs84 [static] | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | r | القطعي WGS 84. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [is_equivalent(ellipsoid1, ellipsoid2)](#is_equivalent_ellipsoid1_ellipsoid2_1) | يحدد ما إذا كان قطعيان متكافئان.<br/>            إذا كان القطعي A متكافئًا مع القطعي B، فإنهما يمتلكان نفس المحور الأكبر للنصف وعكس التسطيح. |
| [is_equivalent(other)](#is_equivalent_other_2) | يحدد ما إذا كان قطعيان متكافئان.<br/>            إذا كان القطعي A متكافئًا مع القطعي B، فإنهما يمتلكان نفس المحور الأكبر للنصف وعكس التسطيح. |


### Constructor: Ellipsoid(name, semi_major_axis, inverse_flattening, identifier) {#Ellipsoid_name_semi_major_axis_inverse_flattening_identifier_1}


```
 Ellipsoid(name, semi_major_axis, inverse_flattening, identifier) 
```

ينشئ قطعًا ناقصًا جديدًا.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم القطعي. |
| semi_major_axis | double | نصف المحور الرئيسي للقطع الناقص. |
| inverse_flattening | double | عكس التسطيح للقطعي. يجب أن يكون 0 لإنشاء كروية. |
| identifier | [Identifier](/psd/python-net/aspose.gis.spatialreferencing/identifier) | معرف القطعي. |

### Method: is_equivalent(ellipsoid1, ellipsoid2)  [static] {#is_equivalent_ellipsoid1_ellipsoid2_1}


```
 is_equivalent(ellipsoid1, ellipsoid2) 
```

يحدد ما إذا كان قطعيان متكافئان.<br/>            إذا كان القطعي A متكافئًا مع القطعي B، فإنهما يمتلكان نفس المحور الأكبر للنصف وعكس التسطيح.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| ellipsoid1 | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | القطعي الأول. |
| ellipsoid2 | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | القطعي الثاني. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة منطقية، تشير إلى ما إذا كان قطعيان متكافئان. |


### Method: is_equivalent(other) {#is_equivalent_other_2}


```
 is_equivalent(other) 
```

يحدد ما إذا كان قطعيان متكافئان.<br/>            إذا كان القطعي A متكافئًا مع القطعي B، فإنهما يمتلكان نفس المحور الأكبر للنصف وعكس التسطيح.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| other | [Ellipsoid](/psd/python-net/aspose.gis.spatialreferencing/ellipsoid) | القطعي الآخر. |

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة منطقية، تشير إلى ما إذا كان قطعيان متكافئان. |


