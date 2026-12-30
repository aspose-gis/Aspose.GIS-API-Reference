---
title: "FeatureAttribute クラス"
type: docs
weight: 840
url: /ja/python-net/aspose.gis/featureattribute/
---

**Summary:** An attribute of a [Feature](/psd/python-net/aspose.gis/feature/).

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeatureAttribute

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Description** |
| :- | :- |
| [FeatureAttribute(name, data_type)](#FeatureAttribute_name_data_type_1) | 新しい [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) クラスのインスタンスを初期化します。 |
| [FeatureAttribute(name, data_type, can_be_null)](#FeatureAttribute_name_data_type_can_be_null_2) | 新しい [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) クラスのインスタンスを初期化します。 |
## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| can_be_null | bool | r/w | このインスタンスが null になるかどうかを示す値を取得します。 |
| can_be_unset | bool | r/w | この属性の値が省略可能かどうかを示す値を取得または設定します。 |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | r/w | 属性のデータ型を取得します。 |
| default_value | object | r/w | 属性の欠損データを示す値を取得または設定します。 |
| has_custom_default_value | bool | r | この属性の事前定義されたデフォルト値がカスタム値で上書きされたかどうかを示す値を取得します。 |
| is_locked | bool | r | この属性がロックされているかどうかを示す値を取得します。 |
| 名前 | string | r/w | 属性の名前を取得します。 |
| precision | Nullable<int> | r/w | 格納する小数点以下の最大桁数を取得または設定します。 |
| type_name | string | r/w | 属性の型名です。 |
| width | Nullable<int> | r/w | 属性の文字表現の許容最大幅を取得または設定します。 |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| lock() | この属性をロックします。 |


### Constructor: FeatureAttribute(name, data_type) {#FeatureAttribute_name_data_type_1}


```
 FeatureAttribute(name, data_type) 
```

新しい [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) クラスのインスタンスを初期化します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 属性の名前です。 |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | 属性のデータ型です。 |

### Constructor: FeatureAttribute(name, data_type, can_be_null) {#FeatureAttribute_name_data_type_can_be_null_2}


```
 FeatureAttribute(name, data_type, can_be_null) 
```

新しい [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) クラスのインスタンスを初期化します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| 名前 | string | 属性の名前です。 |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | 属性のデータ型です。 |
| can_be_null | bool | <see langword="true" /> このインスタンスが null になる可能性がある場合; それ以外の場合は <see langword="false" />。 |

