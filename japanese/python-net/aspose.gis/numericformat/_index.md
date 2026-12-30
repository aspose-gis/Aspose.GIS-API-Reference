---
title: "NumericFormat クラス"
type: docs
weight: 2870
url: /ja/python-net/aspose.gis/numericformat/
---

**Summary:** [NumericFormat](/psd/python-net/aspose.gis/numericformat/) are used to format common numeric types in text.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.NumericFormat

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Description** |
| :- | :- | :- | :- |
| round_trip [static] | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | r | 数値を文字列に変換した際に、同じ数値に再度解析できるように変換し、保証しようとします。<br/>             |
## **Methods**
| **Name** | **Description** |
| :- | :- |
| [flat(significant_digits)](#flat_significant_digits_1) | 数値を指数表記なしの固定小数点テキストに変換します。 |
| [general(precision)](#general_precision_2) | 数値の種類と精度指定子の有無に応じて、固定小数点表記または指数表記のいずれか、よりコンパクトな形式に変換します。<br/>            使用が推奨されます。 |


### Method: flat(significant_digits)  [static] {#flat_significant_digits_1}


```
 flat(significant_digits) 
```

数値を指数表記なしの固定小数点テキストに変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| significant_digits | int | 有効数字の桁数。利用可能な最大精度は "308" です。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | 丸め精度指定子です。 |


### Method: general(precision)  [static] {#general_precision_2}


```
 general(precision) 
```

数値の種類と精度指定子の有無に応じて、固定小数点表記または指数表記のいずれか、よりコンパクトな形式に変換します。<br/>            使用が推奨されます。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| precision | int | 精度は、結果文字列に表示できる有効数字の最大数を定義します。<br/>            精度が 0 の場合、値 "15" が使用されます。利用可能な最大精度は "17" です。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | 一般形式指定子です。 |


