---
title: "KmlGroundOverlayInfo فئة"
type: docs
weight: 20
url: /ar/python-net/aspose.gis.formats.kml.specificfields/kmlgroundoverlayinfo/
---

**Summary:** Specifies object from Kml 'GroundOverlay' node

**Module:** [aspose.gis.formats.kml.specificfields](/psd/python-net/aspose.gis.formats.kml.specificfields/)

**Full Name:** aspose.gis.formats.kml.specificfields.KmlGroundOverlayInfo

**Inheritance:** XmlNodeLink

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| children | [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | r | يحصل على الأطفال. |
| draw_order | double | r/w | DrawOrder لعقدة 'GroundOverlay'. |
| icon | [IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo) | r/w | IconPath لعقدة 'GroundOverlay'. |
| lat_lon_box | [KmlLatLonBox](/psd/python-net/aspose.gis.formats.kml.specificfields/kmllatlonbox) | r/w | يحدد الكائن من عقدة Kml 'LatLonAltBox'. |
| الاسم | string | r/w | اسم تغطية الأرض |
| name_without_prefix | string | r | يحصل على الاسم بدون البادئة. |
| node_name | string | r/w | يحصل أو يعيّن الاسم. |
| node_value | string | r/w | يحصل أو يعيّن القيمة. |
| بادئة | string | r | يحصل على البادئة. |
| الرؤية | bool | r/w | رؤية تغطية الأرض |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add_child(child)](#add_child_child_1) | يضيف الطفل. |
| [as_bool()](#as_bool__2) | يعيد القيمة محوّلة إلى bool |
| [as_double()](#as_double__3) | يعيد القيمة محوّلة إلى double. |
| [as_int()](#as_int__4) | يعيد القيمة محوّلة إلى int. |
| [find_nodes_by_name(name)](#find_nodes_by_name_name_5) | يبحث عن عقد XML بالاسم |
| [get_node_by_name(name)](#get_node_by_name_name_6) | يحصل على العقدة بالاسم. يرجى ملاحظة أن هذه الطريقة ستعيد أول عقدة تم العثور عليها.<br/>            لا يهم في أي مستوى سيتم العثور عليها |
| [get_node_content()](#get_node_content__7) | يحصل على محتوى العقدة. |
| [get_nodes_by_name(names)](#get_nodes_by_name_names_8) | يحصل على جميع العقد بالاسم المحدد. <br/>            لا يهم في أي مستوى سيتم العثور عليها |


### Method: add_child(child) {#add_child_child_1}


```
 add_child(child) 
```

يضيف الطفل.

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| child | [NodeLink](/psd/python-net/aspose.gis/nodelink) | الطفل. |

### Method: as_bool() {#as_bool__2}


```
 as_bool() 
```

يعيد القيمة محوّلة إلى bool

**Returns**

| نوع | الوصف |
| :- | :- |
| bool | قيمة bool للعنصر |


### Method: as_double() {#as_double__3}


```
 as_double() 
```

يعيد القيمة محوّلة إلى double.

**Returns**

| نوع | الوصف |
| :- | :- |
| double | قيمة double للعنصر |


### Method: as_int() {#as_int__4}


```
 as_int() 
```

يعيد القيمة محوّلة إلى int.

**Returns**

| نوع | الوصف |
| :- | :- |
| int | قيمة int للعنصر |


### Method: find_nodes_by_name(name) {#find_nodes_by_name_name_5}


```
 find_nodes_by_name(name) 
```

يبحث عن عقد XML بالاسم

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم العنصر |

**Returns**

| نوع | الوصف |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | مصفوفة من عقد XML بالاسم |


### Method: get_node_by_name(name) {#get_node_by_name_name_6}


```
 get_node_by_name(name) 
```

يحصل على العقدة بالاسم. يرجى ملاحظة أن هذه الطريقة ستعيد أول عقدة تم العثور عليها.<br/>            لا يهم في أي مستوى سيتم العثور عليها

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الاسم | string | اسم العنصر الذي تريد العثور عليه. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | العنصر الموجود باستخدام NodeLink API |


### Method: get_node_content() {#get_node_content__7}


```
 get_node_content() 
```

يحصل على محتوى العقدة.

**Returns**

| نوع | الوصف |
| :- | :- |
| string | محتوى العنصر |


### Method: get_nodes_by_name(names) {#get_nodes_by_name_names_8}


```
 get_nodes_by_name(names) 
```

يحصل على جميع العقد بالاسم المحدد. <br/>            لا يهم في أي مستوى سيتم العثور عليها

**Parameters:**

| معامل | نوع | الوصف |
| :- | :- | :- |
| الأسماء | string | الأسماء. |

**Returns**

| نوع | الوصف |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | مصفوفة العناصر الموجودة. |


