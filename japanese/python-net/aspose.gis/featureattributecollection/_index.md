---
title: "FeatureAttributeCollection クラス"
type: docs
weight: 850
url: /ja/python-net/aspose.gis/featureattributecollection/
---

**Summary:** A [FeatureAttributeCollection](/psd/python-net/aspose.gis/featureattributecollection/) defines what attributes are available for a [Feature](/psd/python-net/aspose.gis/feature/).

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeatureAttributeCollection

**Inheritance:** BaseFeatureAttributeCollection

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| count | int | r | 属性の数を取得します（[Feature](/psd/python-net/aspose.gis/feature/)）。 |
| is_locked | bool | r | 属性コレクションがロックされているかどうかを示す値を取得します。 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [add(attribute)](#add_attribute_1) | コレクションに属性を追加します。 |
| [contains(name)](#contains_name_2) | 属性コレクションが指定された名前の属性を含むかどうかを判断します。 |
| [index_of(name)](#index_of_name_3) | 属性を検索し、そのゼロベースインデックスを返します。 |
| lock() | この属性コレクションをロックし、さらに変更できないようにします。 |
| [remove(index)](#remove_index_4) | コレクションから属性を削除します。 |
| [remove(name)](#remove_name_5) | コレクションから属性を削除します。 |


### Method: add(attribute) {#add_attribute_1}


```
 add(attribute) 
```

コレクションに属性を追加します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| attribute | [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute) | 追加する属性。 |

### Method: contains(name) {#contains_name_2}


```
 contains(name) 
```

属性コレクションが指定された名前の属性を含むかどうかを判断します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 属性の名前。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | <see langword="true" /> 属性コレクションが指定された名前の属性を含む場合; それ以外の場合は <see langword="false" />。 |


### Method: index_of(name) {#index_of_name_3}


```
 index_of(name) 
```

属性を検索し、そのゼロベースインデックスを返します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 属性の名前。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| int | 属性が見つかった場合のコレクション内のゼロベースインデックス。見つからない場合は –1。 |


### Method: remove(index) {#remove_index_4}


```
 remove(index) 
```

コレクションから属性を削除します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| index | int | 属性のインデックス。 |

### Method: remove(name) {#remove_name_5}


```
 remove(name) 
```

コレクションから属性を削除します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 属性の名前。 |

