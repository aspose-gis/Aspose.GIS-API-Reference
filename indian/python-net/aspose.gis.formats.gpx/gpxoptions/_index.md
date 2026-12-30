---
title: "GpxOptions क्लास"
type: docs
weight: 20
url: /hi/python-net/aspose.gis.formats.gpx/gpxoptions/
---

**Summary:** Driver-specific options for GPX format.

**Module:** [aspose.gis.formats.gpx](/psd/python-net/aspose.gis.formats.gpx/)

**Full Name:** aspose.gis.formats.gpx.GpxOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [GpxOptions()](#GpxOptions__1) | नया उदाहरण बनाएं। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | निर्धारित करता है कि प्रत्येक ज्यामिति में एक अनक्लोज़्ड [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) को बंद किया जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| create_midpoints | bool | r/w | निर्धारित करता है कि ज्यामिति के प्रत्येक खंड के मध्य में एक नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| delete_near_points | bool | r/w | निर्धारित करता है कि प्रत्येक ज्यामिति में निकटवर्ती बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| delete_near_points_distance | double | r/w | निर्धारित करता है दूरी को [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/) के लिए। डिफ़ॉल्ट रूप से <see langword="0" />. |
| linearization_tolerance | double | r/w | वक्र ज्यामितियों को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता। |
| m_attribute | string | r/w | निर्धारित करता है कि कौन सा GPX एट्रिब्यूट वेपॉइंट्स, रूट पॉइंट्स और ट्रैक पॉइंट्स के 'M' कोऑर्डिनेट के रूप में निर्यात किया जाएगा।<br/>            व्यवहार [GpxOptions.z_attribute](/psd/python-net/aspose.gis.formats.gpx/gpxoptions/) के समान है, डिफ़ॉल्ट <see langword=\"null\" /> है। |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| nested_attribute_separator | स्ट्रिंग | r | नेस्टेड एट्रिब्यूट नाम और उसके इंडेक्स को अलग करने के लिए स्ट्रिंग। डिफ़ॉल्ट डबल अंडरस्कोर \"__\" है। |
| read_nested_attributes | bool | r/w | निर्धारित करता है कि GPX पॉइंट्स, जैसे 'trkpt' और 'rtept', में आंतरिक एट्रिब्यूट्स हैं या नहीं और क्या उन्हें पढ़ा जाना चाहिए। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| simplify_segments | bool | r/w | निर्धारित करता है कि क्या प्रत्येक ज्यामिति में एक ही खंड पर स्थित बिंदुओं को हटाया जाए। डिफ़ॉल्ट रूप से <see langword="false" />। |
| simplify_segments_distance | double | r/w | निर्धारित करता है दूरी को [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/) के लिए। डिफ़ॉल्ट रूप से <see langword="0" />। |
| validate_geometries_on_write | bool | r/w | निर्धारित करता है कि क्या लेयर में जोड़ते समय ज्यामितियों को मान्य किया जाना चाहिए।<br/>            यदि इसे <see langword="true" /> पर सेट किया जाता है, तो प्रत्येक ज्यामिति के लिए [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) को कॉल किया जाता है जब वह लेयर में जोड़ी जाती है, और यदि मान्यकरण विफल होता है ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) <see langword="false" /> है), तो [GisException](/psd/python-net/aspose.gis/gisexception/) फेंका जाता है। |
| write_polygons_as_lines | bool | r/w | निर्धारित करता है कि क्या बहुभुज या बहुबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है। डिफ़ॉल्ट रूप से <see langword="false" />। |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| z_attribute | स्ट्रिंग | r/w | निर्धारित करता है कि कौन सा GPX एट्रिब्यूट वेपॉइंट्स, रूट पॉइंट्स और ट्रैक पॉइंट्स के 'Z' कोऑर्डिनेट के रूप में निर्यात किया जाएगा।<br/>            यदि <see langword=\"null\" /> - कोई एट्रिब्यूट 'Z' कोऑर्डिनेट के रूप में निर्यात नहीं होगा।<br/>            डिफ़ॉल्ट \"ele\" है।<br/>            संभावित मान सभी GPX XML एट्रिब्यूट के नाम हैं जिन्हें डबल के रूप में प्रतिनिधित्व किया जा सकता है (उदा. \"speed\", \"magvar\", \"geoidheight\" आदि)। |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |


### Constructor: GpxOptions() {#GpxOptions__1}


```
 GpxOptions() 
```

नया उदाहरण बनाएं।

