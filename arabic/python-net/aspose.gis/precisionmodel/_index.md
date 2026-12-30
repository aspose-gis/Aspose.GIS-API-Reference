---
title: "فئة PrecisionModel"
type: docs
weight: 3200
url: /ar/python-net/aspose.gis/precisionmodel/
---

**Summary:** [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) specifies a number of significant digits in a coordinate.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.PrecisionModel

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| exact [static] | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r | يعيد نموذج دقة دقيق.<br/>            وفقًا لنموذج الدقة الدقيق، جميع الأرقام في قيمة مزدوجة ذات أهمية. |
| is_exact | bool | r | يحصل على قيمة تشير إلى ما إذا كان نموذج الدقة هذا دقيقًا. |
| is_rounding | bool | r | يحصل على قيمة تشير إلى ما إذا كان نموذج الدقة هذا يقوم بالتقريب. |
| significant_digits | int | r | يحصل على عدد الأرقام ذات الأهمية في نموذج الدقة إذا كان يقوم بالتقريب. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [rounding(significant_digits)](#rounding_significant_digits_1) | يعيد نموذج دقة التقريب.<br/>            وفقًا لنموذج دقة التقريب، عدد محدود فقط من الأرقام يكون مهمًا. |


### Method: rounding(significant_digits)  [static] {#rounding_significant_digits_1}


```
 rounding(significant_digits) 
```

يعيد نموذج دقة التقريب.<br/>            وفقًا لنموذج دقة التقريب، عدد محدود فقط من الأرقام يكون مهمًا.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| significant_digits | int | عدد الأرقام المهمة. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | نموذج دقة التقريب. |


