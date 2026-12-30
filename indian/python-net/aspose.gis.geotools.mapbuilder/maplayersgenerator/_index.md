---
title: "MapLayersGenerator क्लास"
type: docs
weight: 20
url: /hi/python-net/aspose.gis.geotools.mapbuilder/maplayersgenerator/
---

**Summary:** Map layers generator

**Module:** [aspose.gis.geotools.mapbuilder](/psd/python-net/aspose.gis.geotools.mapbuilder/)

**Full Name:** aspose.gis.geotools.mapbuilder.MapLayersGenerator

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [MapLayersGenerator()](#MapLayersGenerator__1) | MapLayersGenerator class की नई इंस्टेंस को प्रारंभ करता है |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [get_list_of_layers(options)](#get_list_of_layers_options_1) | लेयर्स की सूची प्राप्त करें: roadLayer, buildingLayer, parkLayer, parkRoadLayer, industrialLayer. |
| [produce_map(options)](#produce_map_options_2) | मानचित्र उत्पन्न करें। |


### Constructor: MapLayersGenerator() {#MapLayersGenerator__1}


```
 MapLayersGenerator() 
```

MapLayersGenerator class की नई इंस्टेंस को प्रारंभ करता है

### Method: get_list_of_layers(options)  [static] {#get_list_of_layers_options_1}


```
 get_list_of_layers(options) 
```

लेयर्स की सूची प्राप्त करें: roadLayer, buildingLayer, parkLayer, parkRoadLayer, industrialLayer.

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| options | [MapGeneratorOptions](/psd/python-net/aspose.gis.geotools.mapbuilder/mapgeneratoroptions) | मैप जेनरेटर विकल्प। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| System.Collections.Generic.List<VectorLayer> | जनरेटेड ज्योमेट्री वाली लेयर्स की सूची। |


### Method: produce_map(options)  [static] {#produce_map_options_2}


```
 produce_map(options) 
```

मानचित्र उत्पन्न करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| options | [MapGeneratorOptions](/psd/python-net/aspose.gis.geotools.mapbuilder/mapgeneratoroptions) | मैप जेनरेटर विकल्प। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [Map](/psd/python-net/aspose.gis.rendering/map/) | पूरा किया गया मानचित्र। |


