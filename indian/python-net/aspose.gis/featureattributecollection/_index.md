---
title: "FeatureAttributeCollection क्लास"
type: docs
weight: 850
url: /hi/python-net/aspose.gis/featureattributecollection/
---

**Summary:** A [FeatureAttributeCollection](/psd/python-net/aspose.gis/featureattributecollection/) defines what attributes are available for a [Feature](/psd/python-net/aspose.gis/feature/).

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeatureAttributeCollection

**Inheritance:** BaseFeatureAttributeCollection

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| count | int | r | एक [Feature](/psd/python-net/aspose.gis/feature/) में गुणों की संख्या प्राप्त करता है। |
| is_locked | bool | r | एक मान प्राप्त करता है जो दर्शाता है कि यह गुण संग्रह लॉक है या नहीं। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [add(attribute)](#add_attribute_1) | संग्रह में एक गुण जोड़ता है। |
| [contains(name)](#contains_name_2) | निर्धारित करता है कि क्या गुण संग्रह में निर्दिष्ट नाम वाला गुण मौजूद है। |
| [index_of(name)](#index_of_name_3) | गुण को खोजता है और उसका शून्य-आधारित सूचकांक लौटाता है। |
| lock() | इस गुण संग्रह को लॉक करता है ताकि आगे के संशोधन रोके जा सकें। |
| [remove(index)](#remove_index_4) | संग्रह से गुण को हटाता है। |
| [remove(name)](#remove_name_5) | संग्रह से गुण को हटाता है। |


### Method: add(attribute) {#add_attribute_1}


```
 add(attribute) 
```

संग्रह में एक गुण जोड़ता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute | [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute) | जोड़ने के लिए गुण। |

### Method: contains(name) {#contains_name_2}


```
 contains(name) 
```

निर्धारित करता है कि क्या गुण संग्रह में निर्दिष्ट नाम वाला गुण मौजूद है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | गुण का नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| bool | <see langword=\"true\" /> यदि गुण संग्रह में निर्दिष्ट नाम वाला गुण मौजूद है; अन्यथा, <see langword=\"false\" />। |


### Method: index_of(name) {#index_of_name_3}


```
 index_of(name) 
```

गुण को खोजता है और उसका शून्य-आधारित सूचकांक लौटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | गुण का नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| int | यदि पाया गया हो तो संग्रह में गुण का शून्य-आधारित सूचकांक; अन्यथा, –1। |


### Method: remove(index) {#remove_index_4}


```
 remove(index) 
```

संग्रह से गुण को हटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index | int | गुण का सूचकांक। |

### Method: remove(name) {#remove_name_5}


```
 remove(name) 
```

संग्रह से गुण को हटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | गुण का नाम। |

