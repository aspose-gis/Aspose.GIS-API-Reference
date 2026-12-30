---
title: "KmlLayer क्लास"
type: docs
weight: 140
url: /hi/python-net/aspose.gis.formats.kml/kmllayer/
---

**Summary:** Represents a Kml layer with non-destructive behavior that supports read and writing of features and attributes at one time.<br/>            A Kml layer is a collection of geographic features, stored in a file.

**Module:** [aspose.gis.formats.kml](/psd/python-net/aspose.gis.formats.kml/)

**Full Name:** aspose.gis.formats.kml.KmlLayer

**Inheritance:** VectorLayer

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| attributes | [BaseFeatureAttributeCollection](/psd/python-net/aspose.gis/basefeatureattributecollection) | r | इस [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) में फीचर्स के लिए कस्टम एट्रिब्यूट्स का संग्रह प्राप्त करता है। |
| गणना | int | r | इस लेयर में फीचर्स की संख्या प्राप्त करता है। |
| driver | [Driver](/psd/python-net/aspose.gis/driver) | r | इस लेयर को इंस्टैंशिएट करने वाला [KmlLayer.driver](/psd/python-net/aspose.gis.formats.kml/kmllayer/) प्राप्त करता है। |
| features | [Feature[]](/psd/python-net/aspose.gis/feature) | r | सूची फ़ीचर प्राप्त करता है। |
| geometry_type | [GeometryType](/psd/python-net/aspose.gis.geometries/geometrytype/) | r | लेयर के लिए ज्यामिति का प्रकार प्राप्त करता है। |
| ground_overlay_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlGroundOverlayInfo> | r | GroundOverlay नोड्स से KmlGroundOverlayInfo की सूची |
| network_link_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlNetworkLinkInfo> | r | NetworkLink नोड्स से KmlNetworkLinkInfo की सूची |
| region_list | System.Collections.Generic.List<Aspose.Gis.Formats.Kml.SpecificFields.KmlRegionInfo> | r | Region नोड्स से KmlRegionInfo की सूची |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r | इस लेयर की स्पैशियल रेफ़रेंस सिस्टम प्राप्त करें। KML के लिए यह हमेशा WGS84 है। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [add(feature)](#add_feature_1) | यदि [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/) द्वारा समर्थित हो, तो लेयर में एक नया फीचर जोड़ता है। |
| [add(feature, style)](#add_feature_style_2) | यदि [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/) द्वारा समर्थित हो, तो निर्दिष्ट शैली के साथ लेयर में एक नया फीचर जोड़ता है। |
| [as_in_memory()](#as_in_memory__3) | InMemory फ़ॉर्मेट के रूप में एक लेयर क्लोन बनाएं। |
| [construct_feature()](#construct_feature__4) | एक नया फीचर बनाता है (परंतु लेयर में नहीं जोड़ता) जिसकी एट्रिब्यूट्स इस लेयर के एट्रिब्यूट्स संग्रह से मेल खाते हैं।<br/>            फीचर के डेटा सेट करने के बाद, इसे लेयर में जोड़ने के लिए [VectorLayer.add(feature)](/psd/python-net/aspose.gis/vectorlayer/) का उपयोग करें। |
| [convert(source_path, source_driver, destination_path, destination_driver)](#convert_source_path_source_driver_destination_path_destination_driver_5) | एक लेयर को अलग फ़ॉर्मेट में बदलें। |
| [convert(source_path, source_driver, destination_path, destination_driver)](#convert_source_path_source_driver_destination_path_destination_driver_6) | एक लेयर को अलग फ़ॉर्मेट में बदलें। |
| [convert(source_path, source_driver, destination_path, destination_driver, options)](#convert_source_path_source_driver_destination_path_destination_driver_options_7) | एक लेयर को अलग फ़ॉर्मेट में बदलें। |
| [convert(source_path, source_driver, destination_path, destination_driver, options)](#convert_source_path_source_driver_destination_path_destination_driver_options_8) | एक लेयर को अलग फ़ॉर्मेट में बदलें। |
| [copy_attributes(features_sequence)](#copy_attributes_features_sequence_9) | अन्य [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के गुणों को इस में कॉपी करता है। |
| [copy_attributes(features_sequence, converter)](#copy_attributes_features_sequence_converter_10) | अन्य [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के गुणों को इस में कॉपी करता है। |
| [create(path, driver)](#create_path_driver_11) | लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है। |
| [create(path, driver)](#create_path_driver_12) | लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है। |
| [create(path, driver, options)](#create_path_driver_options_13) | लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है। |
| [create(path, driver, options)](#create_path_driver_options_14) | लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है। |
| [create(path, driver, options, spatial_reference_system)](#create_path_driver_options_spatial_reference_system_15) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [create(path, driver, options, spatial_reference_system)](#create_path_driver_options_spatial_reference_system_16) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [create(path, driver, spatial_reference_system)](#create_path_driver_spatial_reference_system_17) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [create(path, driver, spatial_reference_system)](#create_path_driver_spatial_reference_system_18) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [get_extent()](#get_extent__19) | इस लेयर का स्पैशियल विस्तार प्राप्त करता है। |
| [intersection_by_geometry(layer)](#intersection_by_geometry_layer_20) | ज्यामिति द्वारा एक लेयर को वर्तमान लेयर के साथ इंटरसेक्ट करता है। |
| [join(layer, options)](#join_layer_options_21) | एक लेयर को वर्तमान लेयर से जोड़ता है। |
| [join_by_geometry(layer, options)](#join_by_geometry_layer_options_22) | ज्यामिति द्वारा एक लेयर को वर्तमान लेयर से जोड़ता है। |
| [nearest_to(point)](#nearest_to_point_23) | प्रदान किए गए बिंदु के सबसे निकटतम फीचर को प्राप्त करता है। |
| [nearest_to(x, y)](#nearest_to_x_y_24) | प्रदान किए गए निर्देशांक के सबसे निकटतम फीचर को प्राप्त करता है। |
| [open(path, driver)](#open_path_driver_25) | लेयर को पढ़ने के लिए खोलें। |
| [open(path, driver)](#open_path_driver_26) | लेयर को पढ़ने के लिए खोलें। |
| [open(path, driver, options)](#open_path_driver_options_27) | लेयर को पढ़ने के लिए खोलें। |
| [open(path, driver, options)](#open_path_driver_options_28) | लेयर को पढ़ने के लिए खोलें। |
| [remove_at(index)](#remove_at_index_29) | निर्दिष्ट इंडेक्स पर [Feature](/psd/python-net/aspose.gis/feature/) को हटाएँ। |
| [replace_at(index, feature)](#replace_at_index_feature_30) | निर्दिष्ट इंडेक्स पर [Feature](/psd/python-net/aspose.gis/feature/) को बदलें। |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_31) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [save_to(destination_path, destination_driver)](#save_to_destination_path_destination_driver_32) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_33) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [save_to(destination_path, destination_driver, options)](#save_to_destination_path_destination_driver_options_34) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [split_to()](#split_to__35) | फ़ीचर को ज्यामिति प्रकार के अनुसार विभाजित करता है। |
| [use_attributes_index(index_path, attribute_name, force_rebuild)](#use_attributes_index_index_path_attribute_name_force_rebuild_36) | फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें। |
| [use_attributes_index(index_path, attribute_name, force_rebuild)](#use_attributes_index_index_path_attribute_name_force_rebuild_37) | फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें। |
| [use_spatial_index(index_path, force_rebuild)](#use_spatial_index_index_path_force_rebuild_38) | फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            और Aspose.Gis.VectorLayer.NearestTo(float,float) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें। |
| [use_spatial_index(index_path, force_rebuild)](#use_spatial_index_index_path_force_rebuild_39) | फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            और Aspose.Gis.VectorLayer.NearestTo(float,float) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें। |
| [where_equal(attribute_name, value)](#where_equal_attribute_name_value_40) | प्रदान किए गए मान के बराबर एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है। |
| [where_greater(attribute_name, value)](#where_greater_attribute_name_value_41) | प्रदान किए गए मान से बड़ा एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है। |
| [where_greater_or_equal(attribute_name, value)](#where_greater_or_equal_attribute_name_value_42) | प्रदान किए गए मान से बड़ा या बराबर एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है। |
| [where_intersects(extent)](#where_intersects_extent_43) | विस्तार के आधार पर फ़ीचर को फ़िल्टर करता है। |
| [where_intersects(geometry)](#where_intersects_geometry_44) | प्रदान किए गए ज्यामिति के आधार पर फ़ीचर को फ़िल्टर करता है। |
| [where_intersects(sequence)](#where_intersects_sequence_45) | अन्य फ़ीचर अनुक्रम में सभी ज्यामितियों के यूनियन के आधार पर फ़ीचर को फ़िल्टर करता है। |
| [where_not_equal(attribute_name, value)](#where_not_equal_attribute_name_value_46) | प्रदान किए गए मान के बराबर नहीं एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है। |
| [where_not_null(attribute_name)](#where_not_null_attribute_name_47) | नल के बराबर नहीं एट्रिब्यूट वाले फ़ीचर चुनता है। |
| [where_null(attribute_name)](#where_null_attribute_name_48) | नल के बराबर एट्रिब्यूट वाले फ़ीचर चुनता है। |
| [where_set(attribute_name)](#where_set_attribute_name_49) | विशेषताओं का चयन करता है जिनमें विशेषता सेट है। |
| [where_smaller(attribute_name, value)](#where_smaller_attribute_name_value_50) | विशेषताओं का चयन करता है जिनकी विशेषता मान प्रदान किए गए मान से छोटा है। |
| [where_smaller_or_equal(attribute_name, value)](#where_smaller_or_equal_attribute_name_value_51) | विशेषताओं का चयन करता है जिनकी विशेषता मान प्रदान किए गए मान से छोटा या बराबर है। |
| [where_unset(attribute_name)](#where_unset_attribute_name_52) | विशेषताओं का चयन करता है जहाँ निर्दिष्ट विशेषता सेट नहीं है। |


### Method: add(feature) {#add_feature_1}


```
 add(feature) 
```

यदि [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/) द्वारा समर्थित हो, तो लेयर में एक नया फीचर जोड़ता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | जोड़ने के लिए विशेषता। |

### Method: add(feature, style) {#add_feature_style_2}


```
 add(feature, style) 
```

यदि [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के [VectorLayer.driver](/psd/python-net/aspose.gis/vectorlayer/) द्वारा समर्थित हो, तो निर्दिष्ट शैली के साथ लेयर में एक नया फीचर जोड़ता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | जोड़ने के लिए विशेषता। |
| style | [IFeatureStyle](/psd/python-net/aspose.gis/ifeaturestyle) | विशेषता शैली। अनुपलब्ध शैली को दर्शाने के लिए <see langword="null" /> का उपयोग करें। |

### Method: as_in_memory() {#as_in_memory__3}


```
 as_in_memory() 
```

InMemory फ़ॉर्मेट के रूप में एक लेयर क्लोन बनाएं।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | InMemory लेयर। |


### Method: construct_feature() {#construct_feature__4}


```
 construct_feature() 
```

एक नया फीचर बनाता है (परंतु लेयर में नहीं जोड़ता) जिसकी एट्रिब्यूट्स इस लेयर के एट्रिब्यूट्स संग्रह से मेल खाते हैं।<br/>            फीचर के डेटा सेट करने के बाद, इसे लेयर में जोड़ने के लिए [VectorLayer.add(feature)](/psd/python-net/aspose.gis/vectorlayer/) का उपयोग करें।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | एक नया फीचर। |


### Method: convert(source_path, source_driver, destination_path, destination_driver)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_5}


```
 convert(source_path, source_driver, destination_path, destination_driver) 
```

एक लेयर को अलग फ़ॉर्मेट में बदलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| source_path | स्ट्रिंग | लेयर का पथ जिसे परिवर्तित किया जाएगा। |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destination_path | स्ट्रिंग | परिवर्तन के परिणामस्वरूप बनाई जाने वाली लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### Method: convert(source_path, source_driver, destination_path, destination_driver)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_6}


```
 convert(source_path, source_driver, destination_path, destination_driver) 
```

एक लेयर को अलग फ़ॉर्मेट में बदलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| source_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | लेयर का पथ जिसे परिवर्तित किया जाएगा। |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | परिवर्तन के परिणामस्वरूप बनाई जाने वाली लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### Method: convert(source_path, source_driver, destination_path, destination_driver, options)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_options_7}


```
 convert(source_path, source_driver, destination_path, destination_driver, options) 
```

एक लेयर को अलग फ़ॉर्मेट में बदलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| source_path | स्ट्रिंग | लेयर का पथ जिसे परिवर्तित किया जाएगा। |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destination_path | स्ट्रिंग | परिवर्तन के परिणामस्वरूप बनाई जाने वाली लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| options | [ConversionOptions](/psd/python-net/aspose.gis/conversionoptions) | परिवर्तन प्रक्रिया के विकल्प। |

### Method: convert(source_path, source_driver, destination_path, destination_driver, options)  [static] {#convert_source_path_source_driver_destination_path_destination_driver_options_8}


```
 convert(source_path, source_driver, destination_path, destination_driver, options) 
```

एक लेयर को अलग फ़ॉर्मेट में बदलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| source_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | लेयर का पथ जिसे परिवर्तित किया जाएगा। |
| source_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | स्रोत लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | परिवर्तन के परिणामस्वरूप बनाई जाने वाली लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | गंतव्य लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| options | [ConversionOptions](/psd/python-net/aspose.gis/conversionoptions) | परिवर्तन प्रक्रिया के विकल्प। |

### Method: copy_attributes(features_sequence) {#copy_attributes_features_sequence_9}


```
 copy_attributes(features_sequence) 
```

अन्य [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के गुणों को इस में कॉपी करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | विशेषताओं का अनुक्रम जिससे विशेषताएँ कॉपी की जाएँगी। |

### Method: copy_attributes(features_sequence, converter) {#copy_attributes_features_sequence_converter_10}


```
 copy_attributes(features_sequence, converter) 
```

अन्य [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) के गुणों को इस में कॉपी करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| features_sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | विशेषताओं का अनुक्रम जिससे विशेषताएँ कॉपी की जाएँगी। |
| converter | [IAttributesConverter](/psd/python-net/aspose.gis/iattributesconverter) | एक कस्टम [IAttributesConverter](/psd/python-net/aspose.gis/iattributesconverter/) का उदाहरण जो विशेषताओं को एक‑एक करके प्रोसेस करेगा। |

### Method: create(path, driver)  [static] {#create_path_driver_11}


```
 create(path, driver) 
```

लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑लेखन लेयर। |


### Method: create(path, driver)  [static] {#create_path_driver_12}


```
 create(path, driver) 
```

लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑लेखन लेयर। |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_13}


```
 create(path, driver, options) 
```

लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | ड्राइवर-विशिष्ट विकल्प। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑लेखन लेयर। |


### Method: create(path, driver, options)  [static] {#create_path_driver_options_14}


```
 create(path, driver, options) 
```

लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए इसे खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | ड्राइवर-विशिष्ट विकल्प। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑लेखन लेयर। |


### Method: create(path, driver, options, spatial_reference_system)  [static] {#create_path_driver_options_spatial_reference_system_15}


```
 create(path, driver, options, spatial_reference_system) 
```

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | ड्राइवर-विशिष्ट विकल्प। |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | स्पेशियल रेफ़रेंस सिस्टम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक उदाहरण [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) का। |


### Method: create(path, driver, options, spatial_reference_system)  [static] {#create_path_driver_options_spatial_reference_system_16}


```
 create(path, driver, options, spatial_reference_system) 
```

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | ड्राइवर-विशिष्ट विकल्प। |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | स्पेशियल रेफ़रेंस सिस्टम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक उदाहरण [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) का। |


### Method: create(path, driver, spatial_reference_system)  [static] {#create_path_driver_spatial_reference_system_17}


```
 create(path, driver, spatial_reference_system) 
```

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | स्पेशियल रेफ़रेंस सिस्टम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक उदाहरण [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) का। |


### Method: create(path, driver, spatial_reference_system)  [static] {#create_path_driver_spatial_reference_system_18}


```
 create(path, driver, spatial_reference_system) 
```

लेयर बनाता है और उसे जोड़ने के लिए खोलता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | स्पेशियल रेफ़रेंस सिस्टम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक उदाहरण [VectorLayer](/psd/python-net/aspose.gis/vectorlayer/) का। |


### Method: get_extent() {#get_extent__19}


```
 get_extent() 
```

इस लेयर का स्पैशियल विस्तार प्राप्त करता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [Extent](/psd/python-net/aspose.gis/extent) | इस लेयर का स्थानिक विस्तार। |


### Method: intersection_by_geometry(layer) {#intersection_by_geometry_layer_20}


```
 intersection_by_geometry(layer) 
```

ज्यामिति द्वारा एक लेयर को वर्तमान लेयर के साथ इंटरसेक्ट करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | इंटरसेक्ट करने के लिए एक लेयर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | दो लेयरों के इंटरसेक्शन के परिणामस्वरूप एक नया लेयर। |


### Method: join(layer, options) {#join_layer_options_21}


```
 join(layer, options) 
```

एक लेयर को वर्तमान लेयर से जोड़ता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | जॉइन करने के लिए एक लेयर। |
| options | [JoinOptions](/psd/python-net/aspose.gis.relationship.joins/joinoptions/) | जॉइन पैरामीटर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | दो लेयरों के जॉइन के परिणामस्वरूप एक नया लेयर। |


### Method: join_by_geometry(layer, options) {#join_by_geometry_layer_options_22}


```
 join_by_geometry(layer, options) 
```

ज्यामिति द्वारा एक लेयर को वर्तमान लेयर से जोड़ता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| layer | [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | जॉइन करने के लिए एक लेयर। |
| options | [JoinByGeometryOptions](/psd/python-net/aspose.gis.relationship.joins/joinbygeometryoptions/) | जॉइन पैरामीटर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | दो लेयरों के जॉइन के परिणामस्वरूप एक नया लेयर। |


### Method: nearest_to(point) {#nearest_to_point_23}


```
 nearest_to(point) 
```

प्रदान किए गए बिंदु के सबसे निकटतम फीचर को प्राप्त करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| point | [IPoint](/psd/python-net/aspose.gis.geometries/ipoint/) | बिंदु। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | प्रदान किए गए बिंदु के सबसे निकटतम फीचर। |


### Method: nearest_to(x, y) {#nearest_to_x_y_24}


```
 nearest_to(x, y) 
```

प्रदान किए गए निर्देशांक के सबसे निकटतम फीचर को प्राप्त करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| x | double | निर्देशांक का X। |
| y | double | निर्देशांक का Y। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [Feature](/psd/python-net/aspose.gis/feature) | प्रदान किए गए निर्देशांक के सबसे निकटतम फीचर। |


### Method: open(path, driver)  [static] {#open_path_driver_25}


```
 open(path, driver) 
```

लेयर को पढ़ने के लिए खोलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑पढ़ने योग्य लेयर। |


### Method: open(path, driver)  [static] {#open_path_driver_26}


```
 open(path, driver) 
```

लेयर को पढ़ने के लिए खोलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑पढ़ने योग्य लेयर। |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_27}


```
 open(path, driver, options) 
```

लेयर को पढ़ने के लिए खोलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | ड्राइवर-विशिष्ट विकल्प। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑पढ़ने योग्य लेयर। |


### Method: open(path, driver, options)  [static] {#open_path_driver_options_28}


```
 open(path, driver, options) 
```

लेयर को पढ़ने के लिए खोलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |
| driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | उपयोग करने के लिए ड्राइवर। |
| options | [DriverOptions](/psd/python-net/aspose.gis/driveroptions) | ड्राइवर-विशिष्ट विकल्प। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer](/psd/python-net/aspose.gis/vectorlayer) | एक केवल‑पढ़ने योग्य लेयर। |


### Method: remove_at(index) {#remove_at_index_29}


```
 remove_at(index) 
```

निर्दिष्ट इंडेक्स पर [Feature](/psd/python-net/aspose.gis/feature/) को हटाएँ।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index | int | फ़ीचर का सूचकांक। |

### Method: replace_at(index, feature) {#replace_at_index_feature_30}


```
 replace_at(index, feature) 
```

निर्दिष्ट इंडेक्स पर [Feature](/psd/python-net/aspose.gis/feature/) को बदलें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index | int | फ़ीचर का सूचकांक। |
| feature | [Feature](/psd/python-net/aspose.gis/feature) | सेट करने के लिए फ़ीचर। |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_31}


```
 save_to(destination_path, destination_driver) 
```

फ़ीचर अनुक्रम को लेयर में सहेजता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| destination_path | स्ट्रिंग | आउटपुट लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### Method: save_to(destination_path, destination_driver) {#save_to_destination_path_destination_driver_32}


```
 save_to(destination_path, destination_driver) 
```

फ़ीचर अनुक्रम को लेयर में सहेजता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | आउटपुट लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_33}


```
 save_to(destination_path, destination_driver, options) 
```

फ़ीचर अनुक्रम को लेयर में सहेजता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| destination_path | स्ट्रिंग | आउटपुट लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | सहेजने की प्रक्रिया के विकल्प। |

### Method: save_to(destination_path, destination_driver, options) {#save_to_destination_path_destination_driver_options_34}


```
 save_to(destination_path, destination_driver, options) 
```

फ़ीचर अनुक्रम को लेयर में सहेजता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| destination_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | आउटपुट लेयर का पथ। |
| destination_driver | [FileDriver](/psd/python-net/aspose.gis/filedriver) | आउटपुट लेयर के लिए फ़ॉर्मेट ड्राइवर। |
| options | [SavingOptions](/psd/python-net/aspose.gis/savingoptions) | सहेजने की प्रक्रिया के विकल्प। |

### Method: split_to() {#split_to__35}


```
 split_to() 
```

फ़ीचर को ज्यामिति प्रकार के अनुसार विभाजित करता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [VectorLayer[]](/psd/python-net/aspose.gis/vectorlayer) | एक ही प्रकार की ज्यामिति वाली लेयर्स। |


### Method: use_attributes_index(index_path, attribute_name, force_rebuild) {#use_attributes_index_index_path_attribute_name_force_rebuild_36}


```
 use_attributes_index(index_path, attribute_name, force_rebuild) 
```

फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index_path | स्ट्रिंग | सूचकांक फ़ाइल का पथ। |
| attribute_name | स्ट्रिंग | जिस गुण पर सूचकांक बनाना है उसका नाम। |
| force_rebuild | bool | यदि सूचकांक पहले से मौजूद हो तो भी उसे पुनः बनाना चाहिए या नहीं। |

### Method: use_attributes_index(index_path, attribute_name, force_rebuild) {#use_attributes_index_index_path_attribute_name_force_rebuild_37}


```
 use_attributes_index(index_path, attribute_name, force_rebuild) 
```

फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereGreater``1(string,``0) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | सूचकांक फ़ाइल का पथ। |
| attribute_name | स्ट्रिंग | जिस गुण पर सूचकांक बनाना है उसका नाम। |
| force_rebuild | bool | यदि सूचकांक पहले से मौजूद हो तो भी उसे पुनः बनाना चाहिए या नहीं। |

### Method: use_spatial_index(index_path, force_rebuild) {#use_spatial_index_index_path_force_rebuild_38}


```
 use_spatial_index(index_path, force_rebuild) 
```

फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            और Aspose.Gis.VectorLayer.NearestTo(float,float) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index_path | स्ट्रिंग | सूचकांक फ़ाइल का पथ। |
| force_rebuild | bool | यदि सूचकांक पहले से मौजूद हो तो भी उसे पुनः बनाना चाहिए या नहीं। |

### Method: use_spatial_index(index_path, force_rebuild) {#use_spatial_index_index_path_force_rebuild_39}


```
 use_spatial_index(index_path, force_rebuild) 
```

फ़िल्टर मेथड्स जैसे Aspose.Gis.FeaturesSequence.WhereIntersects(Aspose.Gis.Geometries.IGeometry)<br/>            और Aspose.Gis.VectorLayer.NearestTo(float,float) में एट्रिब्यूट वैल्यू द्वारा फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है।<br/>            यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण को मजबूर करने के लिए <paramref name="forceRebuild" /> का उपयोग करें।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| index_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | सूचकांक फ़ाइल का पथ। |
| force_rebuild | bool | यदि सूचकांक पहले से मौजूद हो तो भी उसे पुनः बनाना चाहिए या नहीं। |

### Method: where_equal(attribute_name, value) {#where_equal_attribute_name_value_40}


```
 where_equal(attribute_name, value) 
```

प्रदान किए गए मान के बराबर एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |
| मान | object | तुलना करने के लिए मान। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जिनका गुण मान प्रदान किए गए मान के बराबर है। |


### Method: where_greater(attribute_name, value) {#where_greater_attribute_name_value_41}


```
 where_greater(attribute_name, value) 
```

प्रदान किए गए मान से बड़ा एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |
| मान | object | तुलना करने के लिए मान। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जिनका गुण मान प्रदान किए गए मान से बड़ा है। |


### Method: where_greater_or_equal(attribute_name, value) {#where_greater_or_equal_attribute_name_value_42}


```
 where_greater_or_equal(attribute_name, value) 
```

प्रदान किए गए मान से बड़ा या बराबर एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |
| मान | object | तुलना करने के लिए मान। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जिनका गुण मान प्रदान किए गए मान से बड़ा या बराबर है। |


### Method: where_intersects(extent) {#where_intersects_extent_43}


```
 where_intersects(extent) 
```

विस्तार के आधार पर फ़ीचर को फ़िल्टर करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| extent | [Extent](/psd/python-net/aspose.gis/extent) | फ़िल्टर सीमा। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जो प्रदान की गई ज्यामिति के साथ प्रतिच्छेद करते हैं। |


### Method: where_intersects(geometry) {#where_intersects_geometry_44}


```
 where_intersects(geometry) 
```

प्रदान किए गए ज्यामिति के आधार पर फ़ीचर को फ़िल्टर करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| geometry | [IGeometry](/psd/python-net/aspose.gis.geometries/igeometry/) | फ़िल्टर ज्यामिति। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जो प्रदान की गई ज्यामिति के साथ प्रतिच्छेद करते हैं। |


### Method: where_intersects(sequence) {#where_intersects_sequence_45}


```
 where_intersects(sequence) 
```

अन्य फ़ीचर अनुक्रम में सभी ज्यामितियों के यूनियन के आधार पर फ़ीचर को फ़िल्टर करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| sequence | [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | अन्य फ़ीचर अनुक्रम। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जो अन्य फ़ीचर अनुक्रम में सभी ज्यामितियों के संघ के साथ प्रतिच्छेद करते हैं। |


### Method: where_not_equal(attribute_name, value) {#where_not_equal_attribute_name_value_46}


```
 where_not_equal(attribute_name, value) 
```

प्रदान किए गए मान के बराबर नहीं एट्रिब्यूट वैल्यू वाले फ़ीचर चुनता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |
| मान | object | तुलना करने के लिए मान। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | फ़ीचर जिनका गुण मान प्रदान किए गए मान के बराबर नहीं है। |


### Method: where_not_null(attribute_name) {#where_not_null_attribute_name_47}


```
 where_not_null(attribute_name) 
```

नल के बराबर नहीं एट्रिब्यूट वाले फ़ीचर चुनता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | null के बराबर नहीं होने वाले एट्रिब्यूट मान वाले फ़ीचर। |


### Method: where_null(attribute_name) {#where_null_attribute_name_48}


```
 where_null(attribute_name) 
```

नल के बराबर एट्रिब्यूट वाले फ़ीचर चुनता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | null के बराबर एट्रिब्यूट मान वाले फ़ीचर। |


### Method: where_set(attribute_name) {#where_set_attribute_name_49}


```
 where_set(attribute_name) 
```

विशेषताओं का चयन करता है जिनमें विशेषता सेट है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | सेट किए गए एट्रिब्यूट मान वाले फ़ीचर। |


### Method: where_smaller(attribute_name, value) {#where_smaller_attribute_name_value_50}


```
 where_smaller(attribute_name, value) 
```

विशेषताओं का चयन करता है जिनकी विशेषता मान प्रदान किए गए मान से छोटा है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |
| मान | object | तुलना करने के लिए मान। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | प्रदान किए गए मान से छोटा एट्रिब्यूट मान वाले फ़ीचर। |


### Method: where_smaller_or_equal(attribute_name, value) {#where_smaller_or_equal_attribute_name_value_51}


```
 where_smaller_or_equal(attribute_name, value) 
```

विशेषताओं का चयन करता है जिनकी विशेषता मान प्रदान किए गए मान से छोटा या बराबर है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |
| मान | object | तुलना करने के लिए मान। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | प्रदान किए गए मान से छोटा या बराबर एट्रिब्यूट मान वाले फ़ीचर। |


### Method: where_unset(attribute_name) {#where_unset_attribute_name_52}


```
 where_unset(attribute_name) 
```

विशेषताओं का चयन करता है जहाँ निर्दिष्ट विशेषता सेट नहीं है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| attribute_name | स्ट्रिंग | फ़िल्टर करने के लिए गुण। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [FeaturesSequence](/psd/python-net/aspose.gis/featuressequence) | अनसेट एट्रिब्यूट मान वाले फ़ीचर। |


