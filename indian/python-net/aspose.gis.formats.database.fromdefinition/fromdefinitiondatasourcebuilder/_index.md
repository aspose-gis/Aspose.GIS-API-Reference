---
title: "FromDefinitionDataSourceBuilder क्लास"
type: docs
weight: 10
url: /hi/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder/
---

**Summary:** Provides the ability to configure a data source object

**Module:** [aspose.gis.formats.database.fromdefinition](/psd/python-net/aspose.gis.formats.database.fromdefinition/)

**Full Name:** aspose.gis.formats.database.fromdefinition.FromDefinitionDataSourceBuilder

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [add_attribute(name, type)](#add_attribute_name_type_1) | फ़ीचर एट्रिब्यूट की जानकारी रखने वाले फ़ील्ड का नाम कॉन्फ़िगर करता है। |
| [build()](#build__2) | यह मेथड [IFromDefinitionDataSource](/psd/python-net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/) का इम्प्लीमेंटेशन प्राप्त करता है। |
| [geometry_field(name)](#geometry_field_name_3) | ज्यामिति निकाले जाने वाले फ़ील्ड का नाम कॉन्फ़िगर करता है। |
| [identity_attribute(name, overwrite_same_key)](#identity_attribute_name_overwrite_same_key_4) | परिवर्तनों को ट्रैक करने की अनिवार्य सेटिंग। |


### Method: add_attribute(name, type) {#add_attribute_name_type_1}


```
 add_attribute(name, type) 
```

फ़ीचर एट्रिब्यूट की जानकारी रखने वाले फ़ील्ड का नाम कॉन्फ़िगर करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | एट्रिब्यूट के लिए डेटाबेस फ़ील्ड का नाम। |
| type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | डेटाबेस से डेटा को जिस प्रकार में परिवर्तित किया जाना चाहिए, उसका प्रकार। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FromDefinitionDataSourceBuilder](/psd/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder) | [FromDefinitionDataSourceBuilder](/psd/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder/) |


### Method: build() {#build__2}


```
 build() 
```

यह मेथड [IFromDefinitionDataSource](/psd/python-net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/) का इम्प्लीमेंटेशन प्राप्त करता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [IFromDefinitionDataSource](/psd/python-net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource) | [IFromDefinitionDataSource](/psd/python-net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/) का इम्प्लीमेंटेशन |


### Method: geometry_field(name) {#geometry_field_name_3}


```
 geometry_field(name) 
```

ज्यामिति निकाले जाने वाले फ़ील्ड का नाम कॉन्फ़िगर करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | ज्यामिति फ़ील्ड का नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FromDefinitionDataSourceBuilder](/psd/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder) | [FromDefinitionDataSourceBuilder](/psd/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder/) |


### Method: identity_attribute(name, overwrite_same_key) {#identity_attribute_name_overwrite_same_key_4}


```
 identity_attribute(name, overwrite_same_key) 
```

परिवर्तनों को ट्रैक करने की अनिवार्य सेटिंग।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | एक फ़ीचर का एट्रिब्यूट जो फ़ीचर को विशिष्ट रूप से पहचानने के लिए माना जाएगा। |
| overwrite_same_key | bool | यदि यह फ़्लैग true पर सेट किया गया है, तो लेयर में पहले से मौजूद समान यूनिक आइडेंटिफ़ायर वाले नए जोड़े गए फ़ीचर को, <br/>            वर्तमान वाला ओवरराइट कर दिया जाएगा, और यदि अंतर पाए जाते हैं तो डेटा को अपडेटेड के रूप में पढ़ा जाएगा।<br/>            अन्यथा, एक एक्सेप्शन फेंका जाएगा। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FromDefinitionDataSourceBuilder](/psd/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder) | [FromDefinitionDataSourceBuilder](/psd/python-net/aspose.gis.formats.database.fromdefinition/fromdefinitiondatasourcebuilder/) |


