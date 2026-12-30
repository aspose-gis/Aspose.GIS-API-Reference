---
title: "FeatureAttribute Sınıfı"
type: docs
weight: 840
url: /tr/python-net/aspose.gis/featureattribute/
---

**Summary:** An attribute of a [Feature](/psd/python-net/aspose.gis/feature/).

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeatureAttribute

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [FeatureAttribute(name, data_type)](#FeatureAttribute_name_data_type_1) | Yeni bir [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) sınıfının örneğini başlatır. |
| [FeatureAttribute(name, data_type, can_be_null)](#FeatureAttribute_name_data_type_can_be_null_2) | Yeni bir [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) sınıfının örneğini başlatır. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| can_be_null | bool | r/w | Bu örneğin null olabileceğini gösteren bir değer alır. |
| can_be_unset | bool | r/w | Bu öznitelik için değerin atlanıp atlanamayacağını gösteren bir değeri alır veya ayarlar. |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | r/w | Öznitelik veri tipini alır. |
| default_value | nesne | r/w | Özellik için eksik veriyi gösteren bir değeri alır veya ayarlar. |
| has_custom_default_value | bool | r | Bu özellik için önceden tanımlı varsayılan değerin özel bir değerle geçersiz kılınıp kılınmadığını gösteren bir değeri alır. |
| is_locked | bool | r | Bu özelliğin kilitli olup olmadığını gösteren bir değeri alır. |
| ad | dize | r/w | Özelliğin adını alır. |
| hassasiyet | Nullable<int> | r/w | Depolanacak maksimum ondalık basamak sayısını alır veya ayarlar. |
| type_name | dize | r/w | Özelliğin tip adı. |
| width | Nullable<int> | r/w | Özelliğin karakter temsili için izin verilen maksimum genişliği alır veya ayarlar. |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| lock() | Bu özelliği kilitler. |


### Constructor: FeatureAttribute(name, data_type) {#FeatureAttribute_name_data_type_1}


```
 FeatureAttribute(name, data_type) 
```

Yeni bir [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) sınıfının örneğini başlatır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| ad | dize | Özelliğin adı. |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | Özelliğin veri tipi. |

### Constructor: FeatureAttribute(name, data_type, can_be_null) {#FeatureAttribute_name_data_type_can_be_null_2}


```
 FeatureAttribute(name, data_type, can_be_null) 
```

Yeni bir [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute/) sınıfının örneğini başlatır.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| ad | dize | Özelliğin adı. |
| data_type | [AttributeDataType](/psd/python-net/aspose.gis/attributedatatype) | Özelliğin veri tipi. |
| can_be_null | bool | <see langword="true" /> eğer bu örnek null olabilir; aksi takdirde, <see langword="false" />. |

