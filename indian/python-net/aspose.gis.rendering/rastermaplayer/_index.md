---
title: "RasterMapLayer क्लास"
type: docs
weight: 250
url: /hi/python-net/aspose.gis.rendering/rastermaplayer/
---

**Summary:** A layer inside [Map](/psd/python-net/aspose.gis.rendering/map/) that represents a raster layer data.

**Module:** [aspose.gis.rendering](/psd/python-net/aspose.gis.rendering/)

**Full Name:** aspose.gis.rendering.RasterMapLayer

**Inheritance:** MapLayer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [RasterMapLayer(layer, colorizer, keep_open)](#RasterMapLayer_layer_colorizer_keep_open_1) | नया इंस्टेंस बनाता है। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| colorizer | [RasterColorizer](/psd/python-net/aspose.gis.rendering.colorizers/rastercolorizer/) | r/w | रास्टर की कोशिकाओं को रेंडर करने के लिए उपयोग किया जाने वाला कलराइज़र। |
| अपारदर्शिता | double | r/w | लेयर की अपारदर्शिता। |
| resampling | [RasterMapResampling](/psd/python-net/aspose.gis.rendering/rastermapresampling) | r/w | मानचित्र पर लेयर के वार्प विकल्पों को निर्दिष्ट करता है। |


### Constructor: RasterMapLayer(layer, colorizer, keep_open) {#RasterMapLayer_layer_colorizer_keep_open_1}


```
 RasterMapLayer(layer, colorizer, keep_open) 
```

नया इंस्टेंस बनाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| layer | [RasterLayer](/psd/python-net/aspose.gis.raster/rasterlayer/) | रास्टर लेयर। |
| colorizer | [RasterColorizer](/psd/python-net/aspose.gis.rendering.colorizers/rastercolorizer/) | लेयर को रेंडर करने के लिए उपयोग किया जाने वाला सिम्बोलाइज़र। यदि <see langword=\"null\" />, डिफ़ॉल्ट कलराइज़र उपयोग किया जाएगा। |
| keep_open | bool | <see langword=\"true\" /> का उपयोग करके लेयर को [VectorMapLayer](/psd/python-net/aspose.gis.rendering/vectormaplayer/) ऑब्जेक्ट डिस्पोज़ होने के बाद खुला छोड़ें; अन्यथा, <see langword=\"false\" />। |

