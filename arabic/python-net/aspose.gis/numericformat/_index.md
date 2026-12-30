---
title: "فئة NumericFormat"
type: docs
weight: 2870
url: /ar/python-net/aspose.gis/numericformat/
---

**Summary:** [NumericFormat](/psd/python-net/aspose.gis/numericformat/) are used to format common numeric types in text.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.NumericFormat

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| round_trip [static] | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | r | يقوم بتحويل ومحاولة ضمان أن القيمة الرقمية التي تم تحويلها إلى<br/>            سلسلة نصية يتم تحليلها مرة أخرى إلى نفس القيمة الرقمية. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [flat(significant_digits)](#flat_significant_digits_1) | تحويل رقم إلى نص ثابت النقطة دون استخدام الترميز العلمي. |
| [general(precision)](#general_precision_2) | تحويل رقم إلى الشكل الأكثر اختصارًا إما ثابت النقطة أو الترميز العلمي،<br/>            اعتمادًا على نوع الرقم وما إذا كان محدد الدقة موجودًا. يُنصح باستخدامه. |


### Method: flat(significant_digits)  [static] {#flat_significant_digits_1}


```
 flat(significant_digits) 
```

تحويل رقم إلى نص ثابت النقطة دون استخدام الترميز العلمي.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| significant_digits | int | عدد الأرقام ذات الدقة المهمة. الحد الأقصى للدقة المتاحة هو "308" |

**Returns**

| نوع | الوصف |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | محدد دقة التقريب. |


### Method: general(precision)  [static] {#general_precision_2}


```
 general(precision) 
```

تحويل رقم إلى الشكل الأكثر اختصارًا إما ثابت النقطة أو الترميز العلمي،<br/>            اعتمادًا على نوع الرقم وما إذا كان محدد الدقة موجودًا. يُنصح باستخدامه.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| دقة | int | تحدد الدقة الحد الأقصى لعدد الأرقام ذات الدقة المهمة التي يمكن أن تظهر في سلسلة النتيجة.<br/>            إذا كانت الدقة صفرًا، يتم استخدام القيمة "15". الحد الأقصى للدقة المتاحة هو "17". |

**Returns**

| نوع | الوصف |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | محدد تنسيق عام. |


