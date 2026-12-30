---
title: "IconInfo Sınıfı"
type: docs
weight: 10
url: /tr/python-net/aspose.gis.formats.kml.specificfields/iconinfo/
---

**Summary:** IconInfo Node from KML Format

**Module:** [aspose.gis.formats.kml.specificfields](/psd/python-net/aspose.gis.formats.kml.specificfields/)

**Full Name:** aspose.gis.formats.kml.specificfields.IconInfo

**Inheritance:** XmlNodeLink

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [IconInfo(link)](#IconInfo_link_1) | [IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo/) sınıfının yeni bir örneğini başlatır. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| children | [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | r | Çocukları alır. |
| href | dize | r/w | href'i alır veya ayarlar. |
| name_without_prefix | dize | r | Ön ek olmadan ismi alır. |
| node_name | dize | r/w | Adı alır veya ayarlar. |
| node_value | dize | r/w | Değeri alır veya ayarlar. |
| ön ek | dize | r | Ön eki alır. |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| [add_child(child)](#add_child_child_1) | Çocuğu ekler. |
| [as_bool()](#as_bool__2) | Değeri bool tipine dönüştürerek döndürür |
| [as_double()](#as_double__3) | Değeri double tipine dönüştürerek döndürür. |
| [as_int()](#as_int__4) | Değeri int tipine dönüştürerek döndürür. |
| [find_nodes_by_name(name)](#find_nodes_by_name_name_5) | İsme göre XML düğümlerini bulur |
| [get_node_by_name(name)](#get_node_by_name_name_6) | Adına göre düğümü alır. Lütfen unutmayın, bu yöntem bulunan ilk Düğümü döndürür.<br/>            Hangi seviyede bulunduğu önemli değildir. |
| [get_node_content()](#get_node_content__7) | Düğümün içeriğini alır. |
| [get_nodes_by_name(names)](#get_nodes_by_name_names_8) | Belirtilen ada sahip tüm düğümleri alır. <br/>            Hangi seviyede bulunduğu önemli değildir. |


### Constructor: IconInfo(link) {#IconInfo_link_1}


```
 IconInfo(link) 
```

[IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo/) sınıfının yeni bir örneğini başlatır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| link | [NodeLink](/psd/python-net/aspose.gis/nodelink) | Oluşturulacağı düğüm |

### Method: add_child(child) {#add_child_child_1}


```
 add_child(child) 
```

Çocuğu ekler.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| child | [NodeLink](/psd/python-net/aspose.gis/nodelink) | Çocuk. |

### Method: as_bool() {#as_bool__2}


```
 as_bool() 
```

Değeri bool tipine dönüştürerek döndürür

**Returns**

| Tür | Açıklama |
| :- | :- |
| bool | Düğümün bool değeri |


### Method: as_double() {#as_double__3}


```
 as_double() 
```

Değeri double tipine dönüştürerek döndürür.

**Returns**

| Tür | Açıklama |
| :- | :- |
| double | Düğümün double değeri |


### Method: as_int() {#as_int__4}


```
 as_int() 
```

Değeri int tipine dönüştürerek döndürür.

**Returns**

| Tür | Açıklama |
| :- | :- |
| int | Düğümün int değeri |


### Method: find_nodes_by_name(name) {#find_nodes_by_name_name_5}


```
 find_nodes_by_name(name) 
```

İsme göre XML düğümlerini bulur

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| ad | dize | Düğümün adı |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | İsme göre XML Düğümlerinin Dizisi |


### Method: get_node_by_name(name) {#get_node_by_name_name_6}


```
 get_node_by_name(name) 
```

Adına göre düğümü alır. Lütfen unutmayın, bu yöntem bulunan ilk Düğümü döndürür.<br/>            Hangi seviyede bulunduğu önemli değildir.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| ad | dize | Bulmak istediğiniz düğümün adı. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | NodeLink API ile bulunan düğüm |


### Method: get_node_content() {#get_node_content__7}


```
 get_node_content() 
```

Düğümün içeriğini alır.

**Returns**

| Tür | Açıklama |
| :- | :- |
| dize | Düğümün içeriği |


### Method: get_nodes_by_name(names) {#get_nodes_by_name_names_8}


```
 get_nodes_by_name(names) 
```

Belirtilen ada sahip tüm düğümleri alır. <br/>            Hangi seviyede bulunduğu önemli değildir.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| adlar | dize | Adlar. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | Bulunan düğümlerin dizisi. |


