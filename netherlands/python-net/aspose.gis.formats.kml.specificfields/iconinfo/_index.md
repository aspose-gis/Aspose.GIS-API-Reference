---
title: "IconInfo Klasse"
type: docs
weight: 10
url: /nl/python-net/aspose.gis.formats.kml.specificfields/iconinfo/
---

**Summary:** IconInfo Node from KML Format

**Module:** [aspose.gis.formats.kml.specificfields](/psd/python-net/aspose.gis.formats.kml.specificfields/)

**Full Name:** aspose.gis.formats.kml.specificfields.IconInfo

**Inheritance:** XmlNodeLink

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschrijving** |
| :- | :- |
| [IconInfo(link)](#IconInfo_link_1) | Initialiseert een nieuw exemplaar van de [IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo/) klasse. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschrijving** |
| :- | :- | :- | :- |
| children | [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | r | Haalt de kinderen op. |
| href | string | r/w | Haalt de href op of stelt deze in. |
| naam_zonder_prefix | string | r | Haalt de naam zonder prefix op. |
| node_name | string | r/w | Haalt de naam op of stelt deze in. |
| node_value | string | r/w | Haalt de waarde op of stelt deze in. |
| voorvoegsel | string | r | Haalt het voorvoegsel op. |
## **Methods**
| **Name** | **Beschrijving** |
| :- | :- |
| [add_child(child)](#add_child_child_1) | Voegt het kind toe. |
| [as_bool()](#as_bool__2) | Retourneert de waarde geconverteerd naar bool |
| [as_double()](#as_double__3) | Retourneert de waarde geconverteerd naar double. |
| [as_int()](#as_int__4) | Retourneert de waarde geconverteerd naar int. |
| [find_nodes_by_name(name)](#find_nodes_by_name_name_5) | Zoekt de XML-knooppunten op naam. |
| [get_node_by_name(name)](#get_node_by_name_name_6) | Haalt het knooppunt op op naam. Let op, deze methode retourneert het eerst gevonden Node.<br/>            Het maakt niet uit op welk niveau het wordt gevonden. |
| [get_node_content()](#get_node_content__7) | Haalt de inhoud van het knooppunt op. |
| [get_nodes_by_name(names)](#get_nodes_by_name_names_8) | Haalt alle knooppunten op met de opgegeven naam. <br/>            Het maakt niet uit op welk niveau ze worden gevonden. |


### Constructor: IconInfo(link) {#IconInfo_link_1}


```
 IconInfo(link) 
```

Initialiseert een nieuw exemplaar van de [IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo/) klasse.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| link | [NodeLink](/psd/python-net/aspose.gis/nodelink) | Het knooppunt waarvan het zal worden aangemaakt |

### Method: add_child(child) {#add_child_child_1}


```
 add_child(child) 
```

Voegt het kind toe.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| child | [NodeLink](/psd/python-net/aspose.gis/nodelink) | Het kind. |

### Method: as_bool() {#as_bool__2}


```
 as_bool() 
```

Retourneert de waarde geconverteerd naar bool

**Returns**

| Type | Beschrijving |
| :- | :- |
| bool | De bool-waarde van het knooppunt |


### Method: as_double() {#as_double__3}


```
 as_double() 
```

Retourneert de waarde geconverteerd naar double.

**Returns**

| Type | Beschrijving |
| :- | :- |
| double | De double-waarde van het knooppunt |


### Method: as_int() {#as_int__4}


```
 as_int() 
```

Retourneert de waarde geconverteerd naar int.

**Returns**

| Type | Beschrijving |
| :- | :- |
| int | De int-waarde van het knooppunt |


### Method: find_nodes_by_name(name) {#find_nodes_by_name_name_5}


```
 find_nodes_by_name(name) 
```

Zoekt de XML-knooppunten op naam.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| naam | string | De naam van het knooppunt |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | Array van XML-knooppunten op naam |


### Method: get_node_by_name(name) {#get_node_by_name_name_6}


```
 get_node_by_name(name) 
```

Haalt het knooppunt op op naam. Let op, deze methode retourneert het eerst gevonden Node.<br/>            Het maakt niet uit op welk niveau het wordt gevonden.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| naam | string | De naam van het knooppunt dat je wilt vinden. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | Het gevonden knooppunt met NodeLink API |


### Method: get_node_content() {#get_node_content__7}


```
 get_node_content() 
```

Haalt de inhoud van het knooppunt op.

**Returns**

| Type | Beschrijving |
| :- | :- |
| string | De inhoud van het knooppunt |


### Method: get_nodes_by_name(names) {#get_nodes_by_name_names_8}


```
 get_nodes_by_name(names) 
```

Haalt alle knooppunten op met de opgegeven naam. <br/>            Het maakt niet uit op welk niveau ze worden gevonden.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| namen | string | De namen. |

**Returns**

| Type | Beschrijving |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | De array van gevonden knooppunten. |


