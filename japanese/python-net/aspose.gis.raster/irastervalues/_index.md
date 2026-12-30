---
title: "IRasterValues クラス"
type: docs
weight: 30
url: /ja/python-net/aspose.gis.raster/irastervalues/
---

**Summary:** Provides access to the values of raster bands.

**Module:** [aspose.gis.raster](/psd/python-net/aspose.gis.raster/)

**Full Name:** aspose.gis.raster.IRasterValues

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **Description** |
| :- | :- |
| [as_boolean(band_index)](#as_boolean_band_index_1) | 指定されたバンドデータを <see langword=\"bool\" /> 値に変換します。 |
| [as_byte(band_index)](#as_byte_band_index_2) | 指定されたバンドデータを <see langword=\"byte\" /> 値に変換します。 |
| [as_double(band_index)](#as_double_band_index_3) | 指定されたバンドデータを <see langword=\"double\" /> 値に変換します。 |
| [as_float(band_index)](#as_float_band_index_4) | 指定されたバンドデータを <see langword=\"float\" /> 値に変換します。 |
| [as_integer(band_index)](#as_integer_band_index_5) | 指定されたバンドデータを <see langword=\"int\" /> 値に変換します。 |
| [as_long(band_index)](#as_long_band_index_6) | 指定されたバンドデータを <see langword=\"long\" /> 値に変換します。 |
| [as_short(band_index)](#as_short_band_index_7) | 指定されたバンドデータを <see langword=\"short\" /> 値に変換します。 |
| [equals_no_data(band_index)](#equals_no_data_band_index_8) | 指定されたバンドで、値が背景または「no data」を表すかどうかをチェックします。 |
| [get_data_type(band_index)](#get_data_type_band_index_9) | 値の型を取得します。 |
| [is_null(band_index)](#is_null_band_index_10) | 指定されたバンドでラスタ値が設定されているかどうかをチェックします。 |


### Method: as_boolean(band_index) {#as_boolean_band_index_1}


```
 as_boolean(band_index) 
```

指定されたバンドデータを <see langword=\"bool\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | 変換された値です。 |


### Method: as_byte(band_index) {#as_byte_band_index_2}


```
 as_byte(band_index) 
```

指定されたバンドデータを <see langword=\"byte\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| byte | 変換された値です。 |


### Method: as_double(band_index) {#as_double_band_index_3}


```
 as_double(band_index) 
```

指定されたバンドデータを <see langword=\"double\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| double | 変換された値です。 |


### Method: as_float(band_index) {#as_float_band_index_4}


```
 as_float(band_index) 
```

指定されたバンドデータを <see langword=\"float\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| float | 変換された値です。 |


### Method: as_integer(band_index) {#as_integer_band_index_5}


```
 as_integer(band_index) 
```

指定されたバンドデータを <see langword=\"int\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| int | 変換された値です。 |


### Method: as_long(band_index) {#as_long_band_index_6}


```
 as_long(band_index) 
```

指定されたバンドデータを <see langword=\"long\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| long | 変換された値です。 |


### Method: as_short(band_index) {#as_short_band_index_7}


```
 as_short(band_index) 
```

指定されたバンドデータを <see langword=\"short\" /> 値に変換します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| short | 変換された値です。 |


### Method: equals_no_data(band_index) {#equals_no_data_band_index_8}


```
 equals_no_data(band_index) 
```

指定されたバンドで、値が背景または「no data」を表すかどうかをチェックします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | 背景または「no data」を表す場合は 'true' を返します。 |


### Method: get_data_type(band_index) {#get_data_type_band_index_9}


```
 get_data_type(band_index) 
```

値の型を取得します。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| [BandTypes](/psd/python-net/aspose.gis.raster/bandtypes) | 値の型です。 |


### Method: is_null(band_index) {#is_null_band_index_10}


```
 is_null(band_index) 
```

指定されたバンドでラスタ値が設定されているかどうかをチェックします。

**Parameters:**

| パラメーター | 型 | 説明 |
| :- | :- | :- |
| band_index | int | バンドのインデックスです。番号は 0 から始まります。 |

**Returns**

| 型 | 説明 |
| :- | :- |
| bool | 存在しない場合は 'false' を返します。 |


