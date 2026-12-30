---
title: "GeoJsonOptions क्लास"
type: docs
weight: 20
url: /hi/python-net/aspose.gis.formats.geojson/geojsonoptions/
---

**Summary:** Driver-specific options for GeoJSON format.

**Module:** [aspose.gis.formats.geojson](/psd/python-net/aspose.gis.formats.geojson/)

**Full Name:** aspose.gis.formats.geojson.GeoJsonOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [GeoJsonOptions()](#GeoJsonOptions__1) | नया उदाहरण बनाएं। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| array_as_string | bool | r/w | क्या स्ट्रिंग, पूर्णांक या वास्तविक संख्याओं के JSon एरे को स्ट्रिंग के रूप में उजागर किया जाए। |
| attributes_skip | bool | r/w | एट्रिब्यूट्स के अनुवाद को नियंत्रित करता है: हाँ - सभी एट्रिब्यूट्स को छोड़ें |
| auto_id | [AutoIds](/psd/python-net/aspose.gis/autoids) | r/w | आईडीज़ को स्वचालित रूप से उत्पन्न करें |
| close_linear_ring | bool | r/w | निर्धारित करता है कि प्रत्येक ज्यामिति में एक अनक्लोज़्ड [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) को बंद किया जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| create_midpoints | bool | r/w | निर्धारित करता है कि ज्यामिति के प्रत्येक खंड के मध्य में एक नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| date_as_string | bool | r/w | क्या JSon तिथि/समय/डेट-टाइम को स्ट्रिंग के रूप में उजागर किया जाए। |
| delete_near_points | bool | r/w | निर्धारित करता है कि प्रत्येक ज्यामिति में निकटवर्ती बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| delete_near_points_distance | double | r/w | निर्धारित करता है दूरी को [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/) के लिए। डिफ़ॉल्ट रूप से <see langword="0" />. |
| विवरण | स्ट्रिंग | r/w | लेयर निर्माण के लिए फीचर संग्रह स्तर पर विवरण |
| geometry_as_collection | bool | r/w | ज्यामितियों के अनुवाद को नियंत्रित करें: हाँ - ज्यामितियों को GeometryCollection प्रकार के साथ लपेटें |
| linearization_tolerance | double | r/w | वक्र ज्यामितियों को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता। |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| नाम | स्ट्रिंग | r/w | लेयर निर्माण के लिए फीचर संग्रह स्तर पर नाम |
| nested_properties_separator | स्ट्रिंग | r/w | एक स्ट्रिंग प्राप्त करता है या सेट करता है जिसका उपयोग नेस्टेड गुणों के घटकों को अलग करने के लिए किया जाता है।<br/>            डिफ़ॉल्ट है "_"। |
| read_bounding_boxes | bool | r/w | निर्धारित करता है कि क्या बाउंडिंग बॉक्स ('bbox') को 'bbox_0', 'bbox_1', आदि नाम वाले गुणों के रूप में पढ़ा जाना चाहिए।<br/>            डिफ़ॉल्ट मान है <see langword=\"false\" />।<br/>            स्ट्रिंग [GeoJsonOptions.nested_properties_separator](/psd/python-net/aspose.gis.formats.geojson/geojsonoptions/) का उपयोग bbox_0, bbox_1,.. नामों में किया जाता है। |
| simplify_segments | bool | r/w | निर्धारित करता है कि क्या प्रत्येक ज्यामिति में एक ही खंड पर स्थित बिंदुओं को हटाया जाए। डिफ़ॉल्ट रूप से <see langword="false" />। |
| simplify_segments_distance | double | r/w | निर्धारित करता है दूरी को [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/) के लिए। डिफ़ॉल्ट रूप से <see langword="0" />। |
| validate_geometries_on_write | bool | r/w | निर्धारित करता है कि क्या लेयर में जोड़ते समय ज्यामितियों को मान्य किया जाना चाहिए।<br/>            यदि इसे <see langword="true" /> पर सेट किया जाता है, तो प्रत्येक ज्यामिति के लिए [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) को कॉल किया जाता है जब वह लेयर में जोड़ी जाती है, और यदि मान्यकरण विफल होता है ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) <see langword="false" /> है), तो [GisException](/psd/python-net/aspose.gis/gisexception/) फेंका जाता है। |
| write_bounding_boxes | bool | r/w | निर्धारित करता है कि क्या GeoJSON ऑब्जेक्ट्स में उनकी ज्यामितियों के लिए निर्देशांक सीमा की जानकारी शामिल की जानी चाहिए।<br/>            यदि इसे <see langword=\"true\" /> पर सेट किया जाता है, तो प्रत्येक ज्यामिति (नल नहीं) के लिए जब वह लेयर में जोड़ी जाती है, एक सदस्य \"bbox\" उत्पन्न किया जाता है।<br/>            डिफ़ॉल्ट मान है <see langword=\"false\" />। |
| write_polygons_as_lines | bool | r/w | निर्धारित करता है कि क्या बहुभुज या बहुबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है। डिफ़ॉल्ट रूप से <see langword="false" />। |
| write_unset_attribute | bool | r/w | क्या अनसेट गुणों को 'null' मान जोड़कर लिखा जाए |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |


### Constructor: GeoJsonOptions() {#GeoJsonOptions__1}


```
 GeoJsonOptions() 
```

नया उदाहरण बनाएं।

