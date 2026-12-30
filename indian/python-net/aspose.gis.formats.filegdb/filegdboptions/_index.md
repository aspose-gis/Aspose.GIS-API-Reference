---
title: "FileGdbOptions क्लास"
type: docs
weight: 30
url: /hi/python-net/aspose.gis.formats.filegdb/filegdboptions/
---

**Summary:** Driver-specific options for FileGDB format.

**Module:** [aspose.gis.formats.filegdb](/psd/python-net/aspose.gis.formats.filegdb/)

**Full Name:** aspose.gis.formats.filegdb.FileGdbOptions

**Inheritance:** DriverOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [FileGdbOptions()](#FileGdbOptions__1) | नया उदाहरण बनाएं। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| close_linear_ring | bool | r/w | निर्धारित करता है कि प्रत्येक ज्यामिति में एक अनक्लोज़्ड [GeometryType.LINEAR_RING](/psd/python-net/aspose.gis.geometries/geometrytype/) को बंद किया जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| coordinate_precision_grid | [FileGdbCoordinatePrecisionGrid](/psd/python-net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid) | r/w | नए लेयर में उपयोग के लिए एक निर्देशांक प्रिसीजन ग्रिड। |
| create_midpoints | bool | r/w | निर्धारित करता है कि ज्यामिति के प्रत्येक खंड के मध्य में एक नया बिंदु जोड़ा जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| delete_near_points | bool | r/w | निर्धारित करता है कि प्रत्येक ज्यामिति में निकटवर्ती बिंदुओं को हटाया जाए या नहीं। डिफ़ॉल्ट <see langword=\"false\" /> है। |
| delete_near_points_distance | double | r/w | निर्धारित करता है दूरी को [DriverOptions.delete_near_points](/psd/python-net/aspose.gis/driveroptions/) के लिए। डिफ़ॉल्ट रूप से <see langword="0" />. |
| ensure_valid_coordinates_range | bool | r/w | क्या निर्देशांक वैध सीमा में होने चाहिए। |
| expected_geometry_type | Nullable<Aspose.Gis.Geometries.GeometryType> | r/w | लेयर के लिए अपेक्षित ज्यामिति प्रकार। यदि यह विकल्प सेट किया जाता है तो हम केवल इस प्रकार की ज्यामितियों को जोड़ने की अनुमति देते हैं। |
| geometry_field_name | स्ट्रिंग | r/w | ज्यामिति फ़ील्ड का नाम। |
| has_m | bool | r/w | लेयर की ज्यामितियों में 'm' निर्देशांक हो सकता है। डिफ़ॉल्ट रूप से true है। |
| has_z | bool | r/w | लेयर की ज्यामितियों में 'z' निर्देशांक हो सकता है। डिफ़ॉल्ट रूप से true है। |
| linearization_tolerance | double | r/w | वक्र ज्यामितियों को रैखिक बनाने के लिए उपयोग करने वाला सहनशीलता। |
| m_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो M निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| m_tolerance | Nullable<double> | r/w | M स्नैपिंग सहनशीलता। |
| object_id_field_name | स्ट्रिंग | r/w | ऑब्जेक्ट ID फ़ील्ड का नाम। |
| simplify_segments | bool | r/w | निर्धारित करता है कि क्या प्रत्येक ज्यामिति में एक ही खंड पर स्थित बिंदुओं को हटाया जाए। डिफ़ॉल्ट रूप से <see langword="false" />। |
| simplify_segments_distance | double | r/w | निर्धारित करता है दूरी को [DriverOptions.simplify_segments](/psd/python-net/aspose.gis/driveroptions/) के लिए। डिफ़ॉल्ट रूप से <see langword="0" />। |
| validate_geometries_on_write | bool | r/w | निर्धारित करता है कि क्या लेयर में जोड़ते समय ज्यामितियों को मान्य किया जाना चाहिए।<br/>            यदि इसे <see langword="true" /> पर सेट किया जाता है, तो प्रत्येक ज्यामिति के लिए [Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) को कॉल किया जाता है जब वह लेयर में जोड़ी जाती है, और यदि मान्यकरण विफल होता है ([Geometry.is_valid](/psd/python-net/aspose.gis.geometries/geometry/) <see langword="false" /> है), तो [GisException](/psd/python-net/aspose.gis/gisexception/) फेंका जाता है। |
| write_polygons_as_lines | bool | r/w | निर्धारित करता है कि क्या बहुभुज या बहुबहुभुज को लाइन्स्ट्रिंग में परिवर्तित करना अनुमति है। डिफ़ॉल्ट रूप से <see langword="false" />। |
| xy_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो X और Y निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| xy_tolerance | Nullable<double> | r/w | X और Y स्नैपिंग सहनशीलता। |
| z_precision_model | [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel) | r/w | एक [PrecisionModel](/psd/python-net/aspose.gis/precisionmodel/) जो Z निर्देशांक पर लागू होगा<br/>            जब ज्यामितियों को [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में जोड़ा जाता है या उन्हें [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) से पढ़ा जाता है।<br/>            डिफ़ॉल्ट मान है [PrecisionModel.exact](/psd/python-net/aspose.gis/precisionmodel/)। |
| z_tolerance | Nullable<double> | r/w | Z स्नैपिंग सहनशीलता। |


### Constructor: FileGdbOptions() {#FileGdbOptions__1}


```
 FileGdbOptions() 
```

नया उदाहरण बनाएं।

