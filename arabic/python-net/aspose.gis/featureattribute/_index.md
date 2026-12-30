---
title: "FeatureAttribute فئة"
type: docs
weight: 840
url: /ar/python-net/aspose.gis/featureattribute/
---

**Summary:** An attribute of a [Feature](/psd/python-net/aspose.gis/feature/).

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeatureAttribute

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [FeatureAttribute(name, data_type)](#FeatureAttribute_name_data_type_1) | ينشئ نسخة جديدة من فئة [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/). |
| [FeatureAttribute(name, data_type, can_be_null)](#FeatureAttribute_name_data_type_can_be_null_2) | ينشئ نسخة جديدة من فئة [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/). |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| can_be_null | bool | r/w | يحصل على قيمة تشير إلى ما إذا كان هذا الكائن يمكن أن يكون فارغًا. |
| can_be_unset | bool | r/w | يحصل أو يضبط قيمة تشير إلى ما إذا كان يمكن إغفال قيمة هذه السمة. |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | r/w | يحصل على نوع البيانات للسمة. |
| default_value | كائن | r/w | يحصل أو يعيّن قيمة للخاصية التي تشير إلى البيانات المفقودة. |
| has_custom_default_value | bool | r | يحصل على قيمة تشير إلى ما إذا تم استبدال القيمة الافتراضية المحددة مسبقًا لهذه الخاصية بقيمة مخصصة. |
| is_locked | bool | r | يحصل على قيمة تشير إلى ما إذا كانت هذه الخاصية مقفلة. |
| الاسم | string | r/w | يحصل على اسم الخاصية. |
| دقة | Nullable<int> | r/w | يحصل أو يعيّن الحد الأقصى لعدد الأرقام العشرية التي يتم تخزينها. |
| type_name | string | r/w | اسم نوع الخاصية. |
| width | Nullable<int> | r/w | يحصل أو يعيّن الحد الأقصى المسموح به لعرض تمثيل الأحرف للخاصية. |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| lock() | يقفل هذه الخاصية. |


### Constructor: FeatureAttribute(name, data_type) {#FeatureAttribute_name_data_type_1}


```
 FeatureAttribute(name, data_type) 
```

ينشئ نسخة جديدة من فئة [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم الخاصية. |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | نوع البيانات للخاصية. |

### Constructor: FeatureAttribute(name, data_type, can_be_null) {#FeatureAttribute_name_data_type_can_be_null_2}


```
 FeatureAttribute(name, data_type, can_be_null) 
```

ينشئ نسخة جديدة من فئة [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/).

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم الخاصية. |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | نوع البيانات للخاصية. |
| can_be_null | bool | <see langword="true" /> إذا كان يمكن أن يكون هذا الكائن فارغًا؛ وإلا <see langword="false" />. |

