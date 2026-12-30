---
title: "DynamicFeature Sınıfı"
type: docs
weight: 650
url: /tr/python-net/aspose.gis/dynamicfeature/
---

**Summary:** A geographic feature composed of a geometry and user-defined attributes.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.DynamicFeature

**Inheritance:** Feature

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | r/w | Özelliğin geometrisini alır veya ayarlar.<br/>            <see langword="null" /> olamaz, eksik geometriyi göstermek için [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/) kullanın. |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| [copy_values(input_feature)](#copy_values_input_feature_1) | Başka bir özelliğin öznitelik değerlerini kopyalar. |
| [get_as_node()](#get_as_node__2) | Özelliği düğüm olarak alır. Bu, özel veri için faydalı olabilir. |
| [get_value(attribute_name)](#get_value_attribute_name_3) | Bir öznitelik değerini alır. |
| [get_value_or_default(attribute_name, default_value)](#get_value_or_default_attribute_name_default_value_4) | Bir öznitelik değerini alır, veya değer ayarlanmamış ya da <c>null</c> ise [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) döndürür. |
| [get_values(values, default_value)](#get_values_values_default_value_5) | Tüm özniteliklerin değerlerini bir dizi olarak döndürür. |
| [get_values(values_count, default_value)](#get_values_values_count_default_value_6) | Tüm özniteliklerin değerlerini bir dizi olarak döndürür. |
| [get_values_dump(default_value)](#get_values_dump_default_value_7) | Tüm özniteliklerin değerlerini bir dizi içinde döndürür.<br/>            Ek bellek tahsisinden kaçınmak için Aspose.Gis.DynamicFeature.GetValues(System.Object,System.Object) yöntemini kullanmayı düşünün. |
| [get_values_list(attribute_name, separator, count)](#get_values_list_attribute_name_separator_count_8) | Öznitelik dizisinin değerlerini bir liste olarak alır. |
| [is_value_null(attribute_name)](#is_value_null_attribute_name_9) | Belirtilen öznitelik açıkça <c>null</c> değerine ayarlanıp ayarlanmadığını belirler. |
| [is_value_set(attribute_name)](#is_value_set_attribute_name_10) | Bu özellikte öznitelik değerinin ayarlanıp ayarlanmadığını kontrol eder. |
| [set_value(attribute_name, value)](#set_value_attribute_name_value_11) | Bir öznitelik için yeni bir değer ayarlar. |
| [set_value_null(attribute_name)](#set_value_null_attribute_name_12) | Öznitelik değerini <c>null</c> olarak ayarlar. |
| [set_values(values)](#set_values_values_13) | Tüm öznitelikler için yeni değerler ayarlar.<br/>            Ayrıca tek bir çağrıda değer ayarlamayı kolaylaştırmak için [DynamicFeature.copy_values(input_feature)](/psd/python-net/aspose.gis/dynamicfeature/) yöntemini kullanmayı düşünün. |
| [unset_value(attribute_name)](#unset_value_attribute_name_14) | Bu özelliğin öznitelik değerini kaldırır. |


### Method: copy_values(input_feature) {#copy_values_input_feature_1}


```
 copy_values(input_feature) 
```

Başka bir özelliğin öznitelik değerlerini kopyalar.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| input_feature | [Feature](/psd/python-net/aspose.gis/feature) | Değerlerin kopyalanacağı özellik. |

### Method: get_as_node() {#get_as_node__2}


```
 get_as_node() 
```

Özelliği düğüm olarak alır. Bu, özel veri için faydalı olabilir.

**Returns**

| Tür | Açıklama |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | Özelliğe olan NodeLink |


### Method: get_value(attribute_name) {#get_value_attribute_name_3}


```
 get_value(attribute_name) 
```

Bir öznitelik değerini alır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Öznitelik adı. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| nesne | Öznitelik değeri. |


### Method: get_value_or_default(attribute_name, default_value) {#get_value_or_default_attribute_name_default_value_4}


```
 get_value_or_default(attribute_name, default_value) 
```

Bir öznitelik değerini alır, veya değer ayarlanmamış ya da <c>null</c> ise [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) döndürür.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Öznitelik adı. |
| default_value | nesne | Öznitelik değeri eksikse döndürülecek değer. Varsayılan değer <see langword="null" />'dır. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| nesne | Öznitelik değeri. |


### Method: get_values(values, default_value) {#get_values_values_default_value_5}


```
 get_values(values, default_value) 
```

Tüm özniteliklerin değerlerini bir dizi olarak döndürür.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| değerler | nesne | Öznitelik değerlerini kopyalamak için dizi. |
| default_value | nesne | Öznitelik değeri eksik (ayarlanmamış) ise döndürülecek değer. Varsayılan değer <see langword="null" />'dır.<br/>            'unset' ve '<see langword="null" />' değerlerini ayırmak için '.Value' kullanılmasını düşünün. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| int | Kopyalanan öznitelik sayısı. |


### Method: get_values(values_count, default_value) {#get_values_values_count_default_value_6}


```
 get_values(values_count, default_value) 
```

Tüm özniteliklerin değerlerini bir dizi olarak döndürür.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| values_count | int | Değer sayısı. |
| default_value | nesne | Öznitelik değeri eksik (ayarlanmamış) ise döndürülecek değer. Varsayılan değer <see langword="null" />'dır.<br/>            'unset' ve '<see langword="null" />' değerlerini ayırmak için '.Value' kullanılmasını düşünün. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| nesne | Kopyalanan öznitelik sayısı. |


### Method: get_values_dump(default_value) {#get_values_dump_default_value_7}


```
 get_values_dump(default_value) 
```

Tüm özniteliklerin değerlerini bir dizi içinde döndürür.<br/>            Ek bellek tahsisinden kaçınmak için Aspose.Gis.DynamicFeature.GetValues(System.Object,System.Object) yöntemini kullanmayı düşünün.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| default_value | nesne | Öznitelik değeri eksik (ayarlanmamış) ise döndürülecek değer. Varsayılan değer <see langword="null" />'dır.<br/>            'unset' ve '<see langword="null" />' değerlerini ayırmak için '.Value' kullanılmasını düşünün. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| nesne | Öznitelik değerlerinin kopyalanacağı yeni bir dizi. |


### Method: get_values_list(attribute_name, separator, count) {#get_values_list_attribute_name_separator_count_8}


```
 get_values_list(attribute_name, separator, count) 
```

Öznitelik dizisinin değerlerini bir liste olarak alır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Öznitelik adı. |
| separator | dize | Dizinin öznitelik adı ve indeks değerini ayırmak için kullanılan bir dize. |
| sayım | int | Döndürülecek değer sayısı (eksik değerler null olarak doldurulur) |

**Returns**

| Tür | Açıklama |
| :- | :- |
| nesne | Dizi indeks değerine göre farklı isimlere sahip özniteliklerin değer listesi. |


### Method: is_value_null(attribute_name) {#is_value_null_attribute_name_9}


```
 is_value_null(attribute_name) 
```

Belirtilen öznitelik açıkça <c>null</c> değerine ayarlanıp ayarlanmadığını belirler.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Öznitelik adı. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| bool | <see langword="true" /> eğer öznitelik değeri <c>null</c> ise; aksi takdirde <see langword="false" />. |


### Method: is_value_set(attribute_name) {#is_value_set_attribute_name_10}


```
 is_value_set(attribute_name) 
```

Bu özellikte öznitelik değerinin ayarlanıp ayarlanmadığını kontrol eder.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Öznitelik adı. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| bool | <see langword="true" /> eğer belirtilen öznitelik için değer ayarlanmışsa; aksi takdirde <see langword="false" />. |


### Method: set_value(attribute_name, value) {#set_value_attribute_name_value_11}


```
 set_value(attribute_name, value) 
```

Bir öznitelik için yeni bir değer ayarlar.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Özelliğin adı. |
| değer | nesne | Öznitelik değeri. |

### Method: set_value_null(attribute_name) {#set_value_null_attribute_name_12}


```
 set_value_null(attribute_name) 
```

Öznitelik değerini <c>null</c> olarak ayarlar.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Özelliğin adı. |

### Method: set_values(values) {#set_values_values_13}


```
 set_values(values) 
```

Tüm öznitelikler için yeni değerler ayarlar.<br/>            Ayrıca tek bir çağrıda değer ayarlamayı kolaylaştırmak için [DynamicFeature.copy_values(input_feature)](/psd/python-net/aspose.gis/dynamicfeature/) yöntemini kullanmayı düşünün.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| değerler | nesne | Yeni değerlerin dizisi. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| int | Ayarlanan öznitelik değerlerinin sayısı. |


### Method: unset_value(attribute_name) {#unset_value_attribute_name_14}


```
 unset_value(attribute_name) 
```

Bu özelliğin öznitelik değerini kaldırır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| attribute_name | dize | Öznitelik adı. |

