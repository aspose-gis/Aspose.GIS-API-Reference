---
title: "DynamicFeature क्लास"
type: docs
weight: 650
url: /hi/python-net/aspose.gis/dynamicfeature/
---

**Summary:** A geographic feature composed of a geometry and user-defined attributes.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.DynamicFeature

**Inheritance:** Feature

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | r/w | फ़ीचर की ज्यामिति प्राप्त करता है या सेट करता है।<br/>            इसे <see langword="null" /> नहीं किया जा सकता, अनुपस्थित ज्यामिति दर्शाने के लिए [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/) का उपयोग करें। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [copy_values(input_feature)](#copy_values_input_feature_1) | एक अन्य फ़ीचर से गुणों के मानों की प्रतिलिपि बनाता है। |
| [get_as_node()](#get_as_node__2) | फ़ीचर को नोड के रूप में प्राप्त करता है। यह कस्टम डेटा के लिए उपयोगी हो सकता है। |
| [get_value(attribute_name)](#get_value_attribute_name_3) | किसी गुण का मान प्राप्त करता है। |
| [get_value_or_default(attribute_name, default_value)](#get_value_or_default_attribute_name_default_value_4) | किसी गुण का मान प्राप्त करता है, या यदि मान सेट नहीं है या <c>null</c> है तो [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) का उपयोग करता है। |
| [get_values(values, default_value)](#get_values_values_default_value_5) | सभी गुणों के मानों को एक एरे में लौटाता है। |
| [get_values(values_count, default_value)](#get_values_values_count_default_value_6) | सभी गुणों के मानों को एक एरे में लौटाता है। |
| [get_values_dump(default_value)](#get_values_dump_default_value_7) | सभी एट्रिब्यूट्स के मानों को एक एरे में लौटाता है।<br/>            अतिरिक्त मेमोरी आवंटन से बचने के लिए Aspose.Gis.DynamicFeature.GetValues(System.Object,System.Object) मेथड का उपयोग करने पर विचार करें। |
| [get_values_list(attribute_name, separator, count)](#get_values_list_attribute_name_separator_count_8) | एट्रिब्यूट्स क्रम का मान सूची के रूप में प्राप्त करता है। |
| [is_value_null(attribute_name)](#is_value_null_attribute_name_9) | निर्धारित करता है कि निर्दिष्ट गुण को स्पष्ट रूप से <c>null</c> मान पर सेट किया गया है या नहीं। |
| [is_value_set(attribute_name)](#is_value_set_attribute_name_10) | जाँचता है कि इस फ़ीचर में गुण का मान सेट है या नहीं। |
| [set_value(attribute_name, value)](#set_value_attribute_name_value_11) | एट्रिब्यूट का नया मान सेट करता है। |
| [set_value_null(attribute_name)](#set_value_null_attribute_name_12) | गुण का मान <c>null</c> पर सेट करता है। |
| [set_values(values)](#set_values_values_13) | सभी एट्रिब्यूट्स के नए मान सेट करता है।<br/>            एक ही कॉल में मान सेट करने को सरल बनाने के लिए [DynamicFeature.copy_values(input_feature)](/psd/python-net/aspose.gis/dynamicfeature/) मेथड का उपयोग करने पर भी विचार करें। |
| [unset_value(attribute_name)](#unset_value_attribute_name_14) | इस फीचर से एट्रिब्यूट मान को हटाता है। |


### Method: copy_values(input_feature) {#copy_values_input_feature_1}


```
 copy_values(input_feature) 
```

एक अन्य फ़ीचर से गुणों के मानों की प्रतिलिपि बनाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| input_feature | [Feature](/psd/python-net/aspose.gis/feature) | वह फीचर जिससे मानों को कॉपी किया जाता है। |

### Method: get_as_node() {#get_as_node__2}


```
 get_as_node() 
```

फ़ीचर को नोड के रूप में प्राप्त करता है। यह कस्टम डेटा के लिए उपयोगी हो सकता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | फ़ीचर के लिए NodeLink |


### Method: get_value(attribute_name) {#get_value_attribute_name_3}


```
 get_value(attribute_name) 
```

किसी गुण का मान प्राप्त करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुण का नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| object | एट्रिब्यूट का मान। |


### Method: get_value_or_default(attribute_name, default_value) {#get_value_or_default_attribute_name_default_value_4}


```
 get_value_or_default(attribute_name, default_value) 
```

किसी गुण का मान प्राप्त करता है, या यदि मान सेट नहीं है या <c>null</c> है तो [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) का उपयोग करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुण का नाम। |
| default_value | object | यदि एट्रिब्यूट मान अनुपलब्ध हो तो लौटाने वाला मान। डिफ़ॉल्ट मान है <see langword="null" />। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| object | एट्रिब्यूट का मान। |


### Method: get_values(values, default_value) {#get_values_values_default_value_5}


```
 get_values(values, default_value) 
```

सभी गुणों के मानों को एक एरे में लौटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| मान | object | एट्रिब्यूट मानों को कॉपी करने के लिए एरे। |
| default_value | object | यदि एट्रिब्यूट मान अनुपलब्ध (अनसेट) हो तो लौटाने वाला मान। डिफ़ॉल्ट मान है <see langword="null" />।<br/>            'अनसेट' और '<see langword="null" />' मानों को अलग करने के लिए '.Value' का उपयोग करने पर विचार करें। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| int | कॉपी किए गए एट्रिब्यूट्स की संख्या। |


### Method: get_values(values_count, default_value) {#get_values_values_count_default_value_6}


```
 get_values(values_count, default_value) 
```

सभी गुणों के मानों को एक एरे में लौटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| values_count | int | मानों की गिनती। |
| default_value | object | यदि एट्रिब्यूट मान अनुपलब्ध (अनसेट) हो तो लौटाने वाला मान। डिफ़ॉल्ट मान है <see langword="null" />।<br/>            'अनसेट' और '<see langword="null" />' मानों को अलग करने के लिए '.Value' का उपयोग करने पर विचार करें। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| object | कॉपी किए गए एट्रिब्यूट्स की संख्या। |


### Method: get_values_dump(default_value) {#get_values_dump_default_value_7}


```
 get_values_dump(default_value) 
```

सभी एट्रिब्यूट्स के मानों को एक एरे में लौटाता है।<br/>            अतिरिक्त मेमोरी आवंटन से बचने के लिए Aspose.Gis.DynamicFeature.GetValues(System.Object,System.Object) मेथड का उपयोग करने पर विचार करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| default_value | object | यदि एट्रिब्यूट मान अनुपलब्ध (अनसेट) हो तो लौटाने वाला मान। डिफ़ॉल्ट मान है <see langword="null" />।<br/>            'अनसेट' और '<see langword="null" />' मानों को अलग करने के लिए '.Value' का उपयोग करने पर विचार करें। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| object | एक नया एरे जिसमें एट्रिब्यूट मानों को कॉपी किया जाएगा। |


### Method: get_values_list(attribute_name, separator, count) {#get_values_list_attribute_name_separator_count_8}


```
 get_values_list(attribute_name, separator, count) 
```

एट्रिब्यूट्स क्रम का मान सूची के रूप में प्राप्त करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुण का नाम। |
| separator | स्ट्रिंग | एक स्ट्रिंग जिसका उपयोग एट्रिब्यूट नाम और क्रम के इंडेक्स मान को अलग करने के लिए किया जाता है। |
| गणना | int | लौटाने के लिए मानों की गिनती (छूटा हुआ मान null से भरा जाएगा) |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| object | एट्रिब्यूट्स के मानों की सूची जिनके नाम क्रम के इंडेक्स मान के अनुसार अलग होते हैं। |


### Method: is_value_null(attribute_name) {#is_value_null_attribute_name_9}


```
 is_value_null(attribute_name) 
```

निर्धारित करता है कि निर्दिष्ट गुण को स्पष्ट रूप से <c>null</c> मान पर सेट किया गया है या नहीं।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुण का नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| bool | <see langword="true" /> यदि एट्रिब्यूट मान <c>null</c> है; अन्यथा, <see langword="false" />। |


### Method: is_value_set(attribute_name) {#is_value_set_attribute_name_10}


```
 is_value_set(attribute_name) 
```

जाँचता है कि इस फ़ीचर में गुण का मान सेट है या नहीं।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुण का नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| bool | <see langword="true" /> यदि निर्दिष्ट एट्रिब्यूट का मान सेट है; अन्यथा, <see langword="false" />। |


### Method: set_value(attribute_name, value) {#set_value_attribute_name_value_11}


```
 set_value(attribute_name, value) 
```

एट्रिब्यूट का नया मान सेट करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुणधर्म का नाम। |
| मान | object | एट्रिब्यूट का मान। |

### Method: set_value_null(attribute_name) {#set_value_null_attribute_name_12}


```
 set_value_null(attribute_name) 
```

गुण का मान <c>null</c> पर सेट करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुणधर्म का नाम। |

### Method: set_values(values) {#set_values_values_13}


```
 set_values(values) 
```

सभी एट्रिब्यूट्स के नए मान सेट करता है।<br/>            एक ही कॉल में मान सेट करने को सरल बनाने के लिए [DynamicFeature.copy_values(input_feature)](/psd/python-net/aspose.gis/dynamicfeature/) मेथड का उपयोग करने पर भी विचार करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| मान | object | नए मानों का एरे। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| int | सेट किए गए एट्रिब्यूट मानों की संख्या। |


### Method: unset_value(attribute_name) {#unset_value_attribute_name_14}


```
 unset_value(attribute_name) 
```

इस फीचर से एट्रिब्यूट मान को हटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | गुण का नाम। |

