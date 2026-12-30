---
title: "KmlGroundOverlayInfo クラス"
type: docs
weight: 20
url: /ja/python-net/aspose.gis.formats.kml.specificfields/kmlgroundoverlayinfo/
---

**Summary:** Specifies object from Kml 'GroundOverlay' node

**Module:** [aspose.gis.formats.kml.specificfields](/psd/python-net/aspose.gis.formats.kml.specificfields/)

**Full Name:** aspose.gis.formats.kml.specificfields.KmlGroundOverlayInfo

**Inheritance:** XmlNodeLink

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| children | [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | r | 子要素を取得します。 |
| draw_order | double | r/w | DrawOrder of 'GroundOverlay' node. |
| icon | [IconInfo](/psd/python-net/aspose.gis.formats.kml.specificfields/iconinfo) | r/w | IconPath of 'GroundOverlay' node. |
| lat_lon_box | [KmlLatLonBox](/psd/python-net/aspose.gis.formats.kml.specificfields/kmllatlonbox) | r/w | Kml の 'LatLonAltBox' ノードからオブジェクトを指定します。 |
| 名前 | string | r/w | Ground Overlay の名前 |
| name_without_prefix | string | r | プレフィックスなしの名前を取得します。 |
| node_name | string | r/w | 名前を取得または設定します。 |
| node_value | string | r/w | 値を取得または設定します。 |
| プレフィックス | string | r | プレフィックスを取得します。 |
| visibility | bool | r/w | Ground Overlay の可視性 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add_child(child)](#add_child_child_1) | 子要素を追加します。 |
| [as_bool()](#as_bool__2) | 値を bool にキャストして返します。 |
| [as_double()](#as_double__3) | 値を double にキャストして返します。 |
| [as_int()](#as_int__4) | int にキャストされた値を返します。 |
| [find_nodes_by_name(name)](#find_nodes_by_name_name_5) | 名前で XML ノードを検索します |
| [get_node_by_name(name)](#get_node_by_name_name_6) | 名前でノードを取得します。注意してください、このメソッドは最初に見つかった Node を返します。<br/>            見つかるレベルは関係ありません |
| [get_node_content()](#get_node_content__7) | ノードの内容を取得します。 |
| [get_nodes_by_name(names)](#get_nodes_by_name_names_8) | 指定された名前のすべてのノードを取得します。 <br/>            見つかるレベルは関係ありません |


### Method: add_child(child) {#add_child_child_1}


```
 add_child(child) 
```

子要素を追加します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| child | [NodeLink](/psd/python-net/aspose.gis/nodelink) | 子要素です。 |

### Method: as_bool() {#as_bool__2}


```
 as_bool() 
```

値を bool にキャストして返します。

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | ノードの bool 値 |


### Method: as_double() {#as_double__3}


```
 as_double() 
```

値を double にキャストして返します。

**Returns**

| 型 | 説明 |
| :- | :- |
| double | ノードの double 値 |


### Method: as_int() {#as_int__4}


```
 as_int() 
```

int にキャストされた値を返します。

**Returns**

| 型 | 説明 |
| :- | :- |
| int | ノードの int 値 |


### Method: find_nodes_by_name(name) {#find_nodes_by_name_name_5}


```
 find_nodes_by_name(name) 
```

名前で XML ノードを検索します

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | ノードの名前 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | 名前で取得した XML ノードの配列 |


### Method: get_node_by_name(name) {#get_node_by_name_name_6}


```
 get_node_by_name(name) 
```

名前でノードを取得します。注意してください、このメソッドは最初に見つかった Node を返します。<br/>            見つかるレベルは関係ありません

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 検索したいノードの名前。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | NodeLink API で見つかったノード |


### Method: get_node_content() {#get_node_content__7}


```
 get_node_content() 
```

ノードの内容を取得します。

**Returns**

| 型 | 説明 |
| :- | :- |
| string | ノードの内容 |


### Method: get_nodes_by_name(names) {#get_nodes_by_name_names_8}


```
 get_nodes_by_name(names) 
```

指定された名前のすべてのノードを取得します。 <br/>            見つかるレベルは関係ありません

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 名前です。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [NodeLink[]](/psd/python-net/aspose.gis/nodelink) | 見つかったノードの配列です。 |


