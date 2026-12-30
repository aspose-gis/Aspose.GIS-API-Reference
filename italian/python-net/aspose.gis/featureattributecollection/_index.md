---
title: "FeatureAttributeCollection Classe"
type: docs
weight: 850
url: /it/python-net/aspose.gis/featureattributecollection/
---

**Summary:** A [FeatureAttributeCollection](/psd/python-net/aspose.gis/featureattributecollection/) defines what attributes are available for a [Feature](/psd/python-net/aspose.gis/feature/).

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.FeatureAttributeCollection

**Inheritance:** BaseFeatureAttributeCollection

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Descrizione** |
| :- | :- | :- | :- |
| count | int | r | Ottiene il numero di attributi in un [Feature](/psd/python-net/aspose.gis/feature/). |
| is_locked | bool | r | Ottiene un valore che indica se questa collezione di attributi è bloccata. |
## **Methods**
| **Name** | **Descrizione** |
| :- | :- |
| [add(attribute)](#add_attribute_1) | Aggiunge un attributo alla collezione. |
| [contains(name)](#contains_name_2) | Determina se la collezione di attributi contiene un attributo con il nome specificato. |
| [index_of(name)](#index_of_name_3) | Cerca l'attributo e restituisce il suo indice a base zero. |
| lock() | Blocca questa collezione di attributi per impedire ulteriori modifiche. |
| [remove(index)](#remove_index_4) | Rimuove l'attributo dalla collezione. |
| [remove(name)](#remove_name_5) | Rimuove l'attributo dalla collezione. |


### Method: add(attribute) {#add_attribute_1}


```
 add(attribute) 
```

Aggiunge un attributo alla collezione.

**Parameters:**

| Parametro | Tipo | Descrizione |
| :- | :- | :- |
| attribute | [FeatureAttribute](/psd/python-net/aspose.gis/featureattribute) | L'attributo da aggiungere. |

### Method: contains(name) {#contains_name_2}


```
 contains(name) 
```

Determina se la collezione di attributi contiene un attributo con il nome specificato.

**Parameters:**

| Parametro | Tipo | Descrizione |
| :- | :- | :- |
| nome | string | Nome dell'attributo. |

**Returns**

| Tipo | Descrizione |
| :- | :- |
| bool | <see langword=\"true\" /> se la collezione di attributi contiene un attributo con il nome specificato; altrimenti, <see langword=\"false\" />. |


### Method: index_of(name) {#index_of_name_3}


```
 index_of(name) 
```

Cerca l'attributo e restituisce il suo indice a base zero.

**Parameters:**

| Parametro | Tipo | Descrizione |
| :- | :- | :- |
| nome | string | Nome dell'attributo. |

**Returns**

| Tipo | Descrizione |
| :- | :- |
| int | L'indice a base zero dell'attributo nella collezione, se trovato; altrimenti, –1. |


### Method: remove(index) {#remove_index_4}


```
 remove(index) 
```

Rimuove l'attributo dalla collezione.

**Parameters:**

| Parametro | Tipo | Descrizione |
| :- | :- | :- |
| index | int | Indice dell'attributo. |

### Method: remove(name) {#remove_name_5}


```
 remove(name) 
```

Rimuove l'attributo dalla collezione.

**Parameters:**

| Parametro | Tipo | Descrizione |
| :- | :- | :- |
| nome | string | Nome dell'attributo. |

