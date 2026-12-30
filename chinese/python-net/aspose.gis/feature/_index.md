---
title: "Feature 类"
type: docs
weight: 830
url: /zh/python-net/aspose.gis/feature/
---

**Summary:** A geographic feature composed of a geometry and user-defined attributes.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.Feature

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **描述** |
| :- | :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | r/w | 获取或设置要素的几何形状。<br/>            不能为 <see langword=\"null\" />，使用 [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/) 表示缺失的几何形状。 |
## **Methods**
| **Name** | **描述** |
| :- | :- |
| [copy_values(input_feature)](#copy_values_input_feature_1) | 从另一个要素复制属性值。 |
| [get_value(attribute_name)](#get_value_attribute_name_2) | 获取属性的值。 |
| [get_value_or_default(attribute_name, default_value)](#get_value_or_default_attribute_name_default_value_3) | 获取属性的值，或者如果该值未设置或为 <c>null</c>，则返回 [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/)。 |
| [get_values(values, default_value)](#get_values_values_default_value_4) | 以数组形式返回所有属性的值。 |
| [get_values(values_count, default_value)](#get_values_values_count_default_value_5) | 以数组形式返回所有属性的值。 |
| [get_values_dump(default_value)](#get_values_dump_default_value_6) | 以数组形式返回所有属性的值。<br/>            考虑使用 Aspose.Gis.Feature.GetValues(int,System.Object) 方法以避免额外的内存分配。 |
| [get_values_list(attribute_name, separator, count)](#get_values_list_attribute_name_separator_count_7) | 获取值列表。List<T> GetValuesList 的非泛型对应。 |
| [is_value_null(attribute_name)](#is_value_null_attribute_name_8) | 确定指定属性是否已显式设置为 <c>null</c> 值。 |
| [is_value_set(attribute_name)](#is_value_set_attribute_name_9) | 检查此要素中是否已设置属性值。 |
| [set_value(attribute_name, value)](#set_value_attribute_name_value_10) | 设置该值。非泛型对应的 void SetValue (string attributeName, T value)。 |
| [set_value_null(attribute_name)](#set_value_null_attribute_name_11) | 将属性的值设置为 <c>null</c>。 |
| [set_values(values)](#set_values_values_12) | 为所有属性设置新值。<br/>            也可以考虑使用 [Feature.copy_values(input_feature)](/psd/python-net/aspose.gis/feature/) 方法，在一次调用中简化设置值的过程。 |
| [unset_value(attribute_name)](#unset_value_attribute_name_13) | 从此要素中移除属性值。 |


### Method: copy_values(input_feature) {#copy_values_input_feature_1}


```
 copy_values(input_feature) 
```

从另一个要素复制属性值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| input_feature | [Feature](/psd/python-net/aspose.gis/feature) | 要从中复制值的要素。 |

### Method: get_value(attribute_name) {#get_value_attribute_name_2}


```
 get_value(attribute_name) 
```

获取属性的值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| object | 属性的值。 |


### Method: get_value_or_default(attribute_name, default_value) {#get_value_or_default_attribute_name_default_value_3}


```
 get_value_or_default(attribute_name, default_value) 
```

获取属性的值，或者如果该值未设置或为 <c>null</c>，则返回 [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/)。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |
| default_value | object | 如果属性值缺失时返回的值。默认值为 <see langword="null" />。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| object | 属性的值。 |


### Method: get_values(values, default_value) {#get_values_values_default_value_4}


```
 get_values(values, default_value) 
```

以数组形式返回所有属性的值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| values | object |  |
| default_value | object | 如果属性值缺失（未设置）时返回的值。默认值为 <see langword="null" />。<br/>            考虑使用 '.Value' 来区分 'unset' 和 '<see langword="null" />' 值。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| int | 已复制的属性数量。 |


### Method: get_values(values_count, default_value) {#get_values_values_count_default_value_5}


```
 get_values(values_count, default_value) 
```

以数组形式返回所有属性的值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| values_count | int | 值的计数。 |
| default_value | object | 如果属性值缺失（未设置）时返回的值。默认值为 <see langword="null" />。<br/>            考虑使用 '.Value' 来区分 'unset' 和 '<see langword="null" />' 值。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| object | 已复制的属性数量。 |


### Method: get_values_dump(default_value) {#get_values_dump_default_value_6}


```
 get_values_dump(default_value) 
```

以数组形式返回所有属性的值。<br/>            考虑使用 Aspose.Gis.Feature.GetValues(int,System.Object) 方法以避免额外的内存分配。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| default_value | object | 如果属性值缺失（未设置）时返回的值。默认值为 <see langword="null" />。<br/>            考虑使用 '.Value' 来区分 'unset' 和 '<see langword="null" />' 值。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| object | 用于复制属性值的新数组。 |


### Method: get_values_list(attribute_name, separator, count) {#get_values_list_attribute_name_separator_count_7}


```
 get_values_list(attribute_name, separator, count) 
```

获取值列表。List<T> GetValuesList 的非泛型对应。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |
| separator | string | 用于分隔属性名称和序列索引值的字符串。 |
| 计数 | int | 要返回的值的计数（缺失的值填充为 null） |

**Returns**

| 类型 | 描述 |
| :- | :- |
| object | 属性值的列表，名称根据序列索引值不同。 |


### Method: is_value_null(attribute_name) {#is_value_null_attribute_name_8}


```
 is_value_null(attribute_name) 
```

确定指定属性是否已显式设置为 <c>null</c> 值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| bool | <see langword="true" /> 如果属性值为 <c>null</c>；否则为 <see langword="false" />。 |


### Method: is_value_set(attribute_name) {#is_value_set_attribute_name_9}


```
 is_value_set(attribute_name) 
```

检查此要素中是否已设置属性值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| bool | <see langword="true" /> 如果已为指定属性设置值；否则为 <see langword="false" />。 |


### Method: set_value(attribute_name, value) {#set_value_attribute_name_value_10}


```
 set_value(attribute_name, value) 
```

设置该值。非泛型对应的 void SetValue (string attributeName, T value)。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |
| 值 | object | 属性的值。 |

### Method: set_value_null(attribute_name) {#set_value_null_attribute_name_11}


```
 set_value_null(attribute_name) 
```

将属性的值设置为 <c>null</c>。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |

### Method: set_values(values) {#set_values_values_12}


```
 set_values(values) 
```

为所有属性设置新值。<br/>            也可以考虑使用 [Feature.copy_values(input_feature)](/psd/python-net/aspose.gis/feature/) 方法，在一次调用中简化设置值的过程。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| values | object | 新值的数组。 |

**Returns**

| 类型 | 描述 |
| :- | :- |
| int | 已设置的属性值数量。 |


### Method: unset_value(attribute_name) {#unset_value_attribute_name_13}


```
 unset_value(attribute_name) 
```

从此要素中移除属性值。

**Parameters:**

| 参数 | 类型 | 描述 |
| :- | :- | :- |
| attribute_name | string | 属性的名称。 |

