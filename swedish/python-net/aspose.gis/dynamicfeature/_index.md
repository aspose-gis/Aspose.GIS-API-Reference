---
title: "DynamicFeature Class"
type: docs
weight: 650
url: /sv/python-net/aspose.gis/dynamicfeature/
---

**Summary:** A geographic feature composed of a geometry and user-defined attributes.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.DynamicFeature

**Inheritance:** Feature

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Beskrivning** |
| :- | :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | r/w | Hämtar eller anger geometri för funktionen.<br/>            Kan inte vara <see langword="null" />, använd [Geometry.null](/psd/python-net/aspose.gis.geometries/geometry/) för att indikera saknad geometri. |
## **Methods**
| **Name** | **Beskrivning** |
| :- | :- |
| [copy_values(input_feature)](#copy_values_input_feature_1) | Kopierar attributvärden från ett annat feature. |
| [get_as_node()](#get_as_node__2) | Hämtar objektet som nod. Detta kan vara användbart för anpassade data |
| [get_value(attribute_name)](#get_value_attribute_name_3) | Hämtar värdet för ett attribut. |
| [get_value_or_default(attribute_name, default_value)](#get_value_or_default_attribute_name_default_value_4) | Hämtar värdet för ett attribut, eller [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) om värdet är odefinierat eller <c>null</c>. |
| [get_values(values, default_value)](#get_values_values_default_value_5) | Returnerar värdena för alla attribut i en array. |
| [get_values(values_count, default_value)](#get_values_values_count_default_value_6) | Returnerar värdena för alla attribut i en array. |
| [get_values_dump(default_value)](#get_values_dump_default_value_7) | Returnerar värdena för alla attribut i en array.<br/>            Överväg att använda Aspose.Gis.DynamicFeature.GetValues(System.Object,System.Object)-metoden för att undvika ytterligare minnesallokering. |
| [get_values_list(attribute_name, separator, count)](#get_values_list_attribute_name_separator_count_8) | Hämtar värdena för en attributsekvens som en lista. |
| [is_value_null(attribute_name)](#is_value_null_attribute_name_9) | Avgör om det angivna attributet har satts explicit till <c>null</c>-värde. |
| [is_value_set(attribute_name)](#is_value_set_attribute_name_10) | Kontrollerar om attributvärdet är satt i detta feature. |
| [set_value(attribute_name, value)](#set_value_attribute_name_value_11) | Sätter ett nytt värde för ett attribut. |
| [set_value_null(attribute_name)](#set_value_null_attribute_name_12) | Sätter attributets värde till <c>null</c>. |
| [set_values(values)](#set_values_values_13) | Sätter nya värden för alla attribut.<br/>            Överväg också att använda [DynamicFeature.copy_values(input_feature)](/psd/python-net/aspose.gis/dynamicfeature/) metoden för att effektivisera att sätta värden i ett anrop. |
| [unset_value(attribute_name)](#unset_value_attribute_name_14) | Tar bort attributvärdet från detta feature. |


### Method: copy_values(input_feature) {#copy_values_input_feature_1}


```
 copy_values(input_feature) 
```

Kopierar attributvärden från ett annat feature.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| input_feature | [Feature](/psd/python-net/aspose.gis/feature) | Feature att kopiera värden från. |

### Method: get_as_node() {#get_as_node__2}


```
 get_as_node() 
```

Hämtar objektet som nod. Detta kan vara användbart för anpassade data

**Returns**

| Typ | Beskrivning |
| :- | :- |
| [NodeLink](/psd/python-net/aspose.gis/nodelink) | NodeLink till funktionen |


### Method: get_value(attribute_name) {#get_value_attribute_name_3}


```
 get_value(attribute_name) 
```

Hämtar värdet för ett attribut.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| object | Värde för attributet. |


### Method: get_value_or_default(attribute_name, default_value) {#get_value_or_default_attribute_name_default_value_4}


```
 get_value_or_default(attribute_name, default_value) 
```

Hämtar värdet för ett attribut, eller [FeatureAttribute.default_value](/psd/python-net/aspose.gis/featureattribute/) om värdet är odefinierat eller <c>null</c>.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |
| default_value | object | Värdet att returnera om attributvärdet saknas. Standardvärdet är <see langword="null" />. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| object | Värde för attributet. |


### Method: get_values(values, default_value) {#get_values_values_default_value_5}


```
 get_values(values, default_value) 
```

Returnerar värdena för alla attribut i en array.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| värden | object | Arrayen som attributvärdena ska kopieras till. |
| default_value | object | Värdet att returnera om attributvärdet saknas (ej satt). Standardvärdet är <see langword="null" />.<br/>            Överväg att använda '.Value' för att skilja mellan 'ej satt' och '<see langword="null" />'-värden. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| int | Ett antal attribut kopierade. |


### Method: get_values(values_count, default_value) {#get_values_values_count_default_value_6}


```
 get_values(values_count, default_value) 
```

Returnerar värdena för alla attribut i en array.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| values_count | int | Antalet värden. |
| default_value | object | Värdet att returnera om attributvärdet saknas (ej satt). Standardvärdet är <see langword="null" />.<br/>            Överväg att använda '.Value' för att skilja mellan 'ej satt' och '<see langword="null" />'-värden. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| object | Ett antal attribut kopierade. |


### Method: get_values_dump(default_value) {#get_values_dump_default_value_7}


```
 get_values_dump(default_value) 
```

Returnerar värdena för alla attribut i en array.<br/>            Överväg att använda Aspose.Gis.DynamicFeature.GetValues(System.Object,System.Object)-metoden för att undvika ytterligare minnesallokering.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| default_value | object | Värdet att returnera om attributvärdet saknas (ej satt). Standardvärdet är <see langword="null" />.<br/>            Överväg att använda '.Value' för att skilja mellan 'ej satt' och '<see langword="null" />'-värden. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| object | En ny array att kopiera attributvärdena till. |


### Method: get_values_list(attribute_name, separator, count) {#get_values_list_attribute_name_separator_count_8}


```
 get_values_list(attribute_name, separator, count) 
```

Hämtar värdena för en attributsekvens som en lista.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |
| separator | string | En sträng som används för att separera attributnamn och indexvärde i en sekvens. |
| antal | int | Antal värden att returnera (saknade värden fylls i som null) |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| object | Lista över värden för attributen vars namn skiljer sig åt efter sekvensens indexvärde. |


### Method: is_value_null(attribute_name) {#is_value_null_attribute_name_9}


```
 is_value_null(attribute_name) 
```

Avgör om det angivna attributet har satts explicit till <c>null</c>-värde.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om attributvärdet är <c>null</c>; annars <see langword="false" />. |


### Method: is_value_set(attribute_name) {#is_value_set_attribute_name_10}


```
 is_value_set(attribute_name) 
```

Kontrollerar om attributvärdet är satt i detta feature.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| bool | <see langword="true" /> om värdet för det angivna attributet är satt; annars <see langword="false" />. |


### Method: set_value(attribute_name, value) {#set_value_attribute_name_value_11}


```
 set_value(attribute_name, value) 
```

Sätter ett nytt värde för ett attribut.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |
| värde | object | Värdet på attributet. |

### Method: set_value_null(attribute_name) {#set_value_null_attribute_name_12}


```
 set_value_null(attribute_name) 
```

Sätter attributets värde till <c>null</c>.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |

### Method: set_values(values) {#set_values_values_13}


```
 set_values(values) 
```

Sätter nya värden för alla attribut.<br/>            Överväg också att använda [DynamicFeature.copy_values(input_feature)](/psd/python-net/aspose.gis/dynamicfeature/) metoden för att effektivisera att sätta värden i ett anrop.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| värden | object | Arrayen med nya värden. |

**Returns**

| Typ | Beskrivning |
| :- | :- |
| int | Antalet attributvärden som har satts. |


### Method: unset_value(attribute_name) {#unset_value_attribute_name_14}


```
 unset_value(attribute_name) 
```

Tar bort attributvärdet från detta feature.

**Parameters:**

| Parameter | Typ | Beskrivning |
| :- | :- | :- |
| attribute_name | string | Namnet på attributet. |

