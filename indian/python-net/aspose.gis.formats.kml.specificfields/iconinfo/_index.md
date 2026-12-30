---
title: "IconInfo क्लास"
type: docs
weight: 10
url: /hi/python-net/aspose.gis.formats.kml.specificfields/iconinfo/
---

**Summary:** IconInfo Node from KML Format

**Module:** [aspose.gis.formats.kml.specificfields](/psd/python-net/aspose.gis.formats.kml.specificfields/)

**Full Name:** aspose.gis.formats.kml.specificfields.IconInfo

**Inheritance:** XmlNodeLink

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [IconInfo(link)](#IconInfo_link_1) | [IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo/) क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| children | [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | r | संतानों को प्राप्त करता है। |
| href | स्ट्रिंग | r/w | href को प्राप्त करता है या सेट करता है। |
| name_without_prefix | स्ट्रिंग | r | प्रिफिक्स के बिना नाम प्राप्त करता है। |
| node_name | स्ट्रिंग | r/w | नाम को प्राप्त करता है या सेट करता है। |
| node_value | स्ट्रिंग | r/w | मान को प्राप्त करता है या सेट करता है। |
| प्रिफिक्स | स्ट्रिंग | r | प्रिफिक्स प्राप्त करता है। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [add_child(child)](#add_child_child_1) | संतान को जोड़ता है। |
| [as_bool()](#as_bool__2) | मान को bool में कास्ट करके लौटाता है। |
| [as_double()](#as_double__3) | मान को double में कास्ट करके लौटाता है। |
| [as_int()](#as_int__4) | मान को int में कास्ट करके लौटाता है। |
| [find_nodes_by_name(name)](#find_nodes_by_name_name_5) | नाम द्वारा XML नोड्स खोजता है |
| [get_node_by_name(name)](#get_node_by_name_name_6) | नाम द्वारा नोड को प्राप्त करता है। कृपया ध्यान दें, यह विधि पहला मिला हुआ Node लौटाएगी।<br/>            यह मायने नहीं रखता कि यह किस स्तर पर पाया गया है। |
| [get_node_content()](#get_node_content__7) | नोड की सामग्री प्राप्त करता है। |
| [get_nodes_by_name(names)](#get_nodes_by_name_names_8) | निर्दिष्ट नाम वाले सभी नोड्स को प्राप्त करता है। <br/>            यह मायने नहीं रखता कि यह किस स्तर पर पाया गया है। |


### Constructor: IconInfo(link) {#IconInfo_link_1}


```
 IconInfo(link) 
```

[IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo/) क्लास का एक नया इंस्टेंस प्रारंभ करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| link | [NodeLink](/psd/python-net/aspose.gis/nodelink) | वह नोड जिससे इसे बनाया जाएगा |

### Method: add_child(child) {#add_child_child_1}


```
 add_child(child) 
```

संतान को जोड़ता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| child | [NodeLink](/psd/python-net/aspose.gis/nodelink) | संतान। |

### Method: as_bool() {#as_bool__2}


```
 as_bool() 
```

मान को bool में कास्ट करके लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| bool | नोड का बूल मान |


### Method: as_double() {#as_double__3}


```
 as_double() 
```

मान को double में कास्ट करके लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| double | नोड का डबल मान |


### Method: as_int() {#as_int__4}


```
 as_int() 
```

मान को int में कास्ट करके लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| int | नोड का इंट मान |


### Method: find_nodes_by_name(name) {#find_nodes_by_name_name_5}


```
 find_nodes_by_name(name) 
```

नाम द्वारा XML नोड्स खोजता है

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | नोड का नाम |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | नाम द्वारा XML नोड्स की एरे |


### Method: get_node_by_name(name) {#get_node_by_name_name_6}


```
 get_node_by_name(name) 
```

नाम द्वारा नोड को प्राप्त करता है। कृपया ध्यान दें, यह विधि पहला मिला हुआ Node लौटाएगी।<br/>            यह मायने नहीं रखता कि यह किस स्तर पर पाया गया है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | वह नोड जिसका आप खोज करना चाहते हैं, उसका नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | NodeLink API के साथ मिला नोड |


### Method: get_node_content() {#get_node_content__7}


```
 get_node_content() 
```

नोड की सामग्री प्राप्त करता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| स्ट्रिंग | नोड की सामग्री |


### Method: get_nodes_by_name(names) {#get_nodes_by_name_names_8}


```
 get_nodes_by_name(names) 
```

निर्दिष्ट नाम वाले सभी नोड्स को प्राप्त करता है। <br/>            यह मायने नहीं रखता कि यह किस स्तर पर पाया गया है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| नाम | स्ट्रिंग | नाम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | मिले हुए नोड्स की एरे। |


