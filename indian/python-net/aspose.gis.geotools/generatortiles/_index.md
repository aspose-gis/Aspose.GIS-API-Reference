---
title: "GeneratorTiles क्लास"
type: docs
weight: 10
url: /hi/python-net/aspose.gis.geotools/generatortiles/
---

**Summary:** Generator of tiles

**Module:** [aspose.gis.geotools](/psd/python-net/aspose.gis.geotools/)

**Full Name:** aspose.gis.geotools.GeneratorTiles

**Aspose.PSD Version:** 25.9.0

## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [generate_tiles(layer, out_directory, zoom, extent, options)](#generate_tiles_layer_out_directory_zoom_extent_options_1) | ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें। |
| [generate_tiles(layer, out_directory, zoom, options)](#generate_tiles_layer_out_directory_zoom_options_2) | ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें। |
| [generate_tiles(layers, out_directory, zoom, extent, options)](#generate_tiles_layers_out_directory_zoom_extent_options_3) | ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें। |
| [generate_tiles(layers, out_directory, zoom, options)](#generate_tiles_layers_out_directory_zoom_options_4) | ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें। |


### Method: generate_tiles(layer, out_directory, zoom, extent, options)  [static] {#generate_tiles_layer_out_directory_zoom_extent_options_1}


```
 generate_tiles(layer, out_directory, zoom, extent, options) 
```

ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | स्ट्रिंग | आउटपुट डायरेक्टरी |
| ज़ूम | int | टाइल्स के लिए ज़ूम स्तर |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | टाइल्स रेंडर करने के लिए बाउंडिंग बॉक्स |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | टाइल्स को रेंडर करने के विकल्प |

### Method: generate_tiles(layer, out_directory, zoom, options)  [static] {#generate_tiles_layer_out_directory_zoom_options_2}


```
 generate_tiles(layer, out_directory, zoom, options) 
```

ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) |  |
| out_directory | स्ट्रिंग | आउटपुट डायरेक्टरी |
| ज़ूम | int | टाइल्स के लिए ज़ूम स्तर |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | टाइल्स को रेंडर करने के विकल्प |

### Method: generate_tiles(layers, out_directory, zoom, extent, options)  [static] {#generate_tiles_layers_out_directory_zoom_extent_options_3}


```
 generate_tiles(layers, out_directory, zoom, extent, options) 
```

ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| लेयर्स | System.Collections.Generic.IEnumerable<VectorLayer> | इनपुट लेयर्स |
| out_directory | स्ट्रिंग | आउटपुट डायरेक्टरी |
| ज़ूम | int | टाइल्स के लिए ज़ूम स्तर |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | टाइल्स रेंडर करने के लिए बाउंडिंग बॉक्स |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | टाइल्स को रेंडर करने के विकल्प |

### Method: generate_tiles(layers, out_directory, zoom, options)  [static] {#generate_tiles_layers_out_directory_zoom_options_4}


```
 generate_tiles(layers, out_directory, zoom, options) 
```

ज़ूम के साथ टाइल्स उत्पन्न करके आउटपुट डायरेक्टरी में रखें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| लेयर्स | System.Collections.Generic.IEnumerable<VectorLayer> | इनपुट लेयर्स |
| out_directory | स्ट्रिंग | आउटपुट डायरेक्टरी |
| ज़ूम | int | टाइल्स के लिए ज़ूम स्तर |
| options | [GeneratorTilesRenderOptions](/psd/python-net/aspose.gis.geotools/generatortilesrenderoptions) | टाइल्स को रेंडर करने के विकल्प |

