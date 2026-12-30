---
title: "MultiStreamPath क्लास"
type: docs
weight: 2760
url: /hi/python-net/aspose.gis/multistreampath/
---

**Summary:** This class works with formats which contains several files.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.MultiStreamPath

**Inheritance:** AbstractPath

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [MultiStreamPath(entry_file_name, file_names, streams)](#MultiStreamPath_entry_file_name_file_names_streams_1) | एक नया इंस्टेंस इनिशियलाइज़ करता है [MultiStreamPath](/psd/python-net/aspose.gis/multistreampath/) क्लास का। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| location | स्ट्रिंग | r | इस <c>AbstractPath</c> के स्थान का स्ट्रिंग प्रतिनिधित्व प्राप्त करता है। |
| separator | char | r | डायरेक्टरी स्तरों को अलग करने के लिए उपयोग किए जाने वाले सेपरेटर कैरेक्टर को प्राप्त करता है [MultiStreamPath.location](/psd/python-net/aspose.gis/multistreampath/) स्ट्रिंग का। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [combine(location)](#combine_location_1) | इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) को निर्दिष्ट पथ घटकों के साथ मिलाता है। |
| delete() | इस पथ द्वारा इंगित फ़ाइल को हटाता है। |
| [from_local_path(path)](#from_local_path_path_2) | स्थानीय फ़ाइल प्रणाली पर एक स्थान का प्रतिनिधित्व करने वाला एक [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) बनाता है। |
| [from_stream(stream)](#from_stream_stream_3) | एक स्ट्रीम से एक [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) बनाता है। |
| [get_extension()](#get_extension__4) | इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का एक्सटेंशन लौटाता है। |
| [get_file_name()](#get_file_name__5) | इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का फ़ाइल नाम और एक्सटेंशन लौटाता है। |
| [get_file_name_without_extension()](#get_file_name_without_extension__6) | इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का फ़ाइल नाम, बिना एक्सटेंशन के, लौटाता है। |
| [is_file()](#is_file__7) | एक मान प्राप्त करता है जो दर्शाता है कि क्या यह पथ किसी मौजूदा फ़ाइल की ओर संकेत करता है जिसे पढ़ने के लिए खोला जा सकता है। |
| [list_directory()](#list_directory__8) | यदि यह एक निर्देशिका है, तो इस <c>AbstractPath</c> के अंदर स्थित पथों को लौटाता है। |
| [open(access)](#open_access_9) | डेटा तक पहुँचने के लिए एक पथ के रूप में खुले स्ट्रीमिंग मल्टी‑फ़ाइल फ़ॉर्मेट्स का एक सेट सारांशित करता है। |
| [with_extension(new_extension)](#with_extension_new_extension_10) | फ़ाइल एक्सटेंशन को निर्दिष्ट मान में बदलकर एक नया [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) लौटाता है। |


### Constructor: MultiStreamPath(entry_file_name, file_names, streams) {#MultiStreamPath_entry_file_name_file_names_streams_1}


```
 MultiStreamPath(entry_file_name, file_names, streams) 
```

एक नया इंस्टेंस इनिशियलाइज़ करता है [MultiStreamPath](/psd/python-net/aspose.gis/multistreampath/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| entry_file_name | स्ट्रिंग | एंट्री फ़ाइल का नाम। |
| file_names | स्ट्रिंग | फ़ाइल नाम। |
| streams | _io.BufferedRandom[] | स्ट्रीम्स। |

### Method: combine(location) {#combine_location_1}


```
 combine(location) 
```

इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) को निर्दिष्ट पथ घटकों के साथ मिलाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| location | string | इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) में जोड़ने के लिए एक पथ घटक। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | एक नया [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) जो एक [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) की ओर संकेत करता है, जो इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) के स्थानों और<br/>            तर्क के संयोजन से बना है। |


### Method: from_local_path(path)  [static] {#from_local_path_path_2}


```
 from_local_path(path) 
```

स्थानीय फ़ाइल प्रणाली पर एक स्थान का प्रतिनिधित्व करने वाला एक [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) बनाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पथ | स्ट्रिंग | स्थानीय फ़ाइल प्रणाली पर एक पथ, जैसे <c>"C:\\file.shp"</c> या <c>"D:\\directory\\"</c>। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | <paramref name="path" /> द्वारा परिभाषित स्थान का प्रतिनिधित्व करने वाला एक [AbstractPath](/psd/python-net/aspose.gis/abstractpath/)। |


### Method: from_stream(stream)  [static] {#from_stream_stream_3}


```
 from_stream(stream) 
```

एक स्ट्रीम से एक [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) बनाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| stream | _io.BufferedRandom | [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) बनाने के लिए एक स्ट्रीम। <c>Aspose.GIS</c> स्ट्रीम को नष्ट नहीं करता है। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | निर्दिष्ट स्ट्रीम को अपनी सामग्री के रूप में रखने वाला एक [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का उदाहरण। |


### Method: get_extension() {#get_extension__4}


```
 get_extension() 
```

इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का एक्सटेंशन लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| string | इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) (समेत अवधि ".") या<br/>            यदि [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) में कोई एक्सटेंशन नहीं है तो खाली स्ट्रिंग। |


### Method: get_file_name() {#get_file_name__5}


```
 get_file_name() 
```

इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का फ़ाइल नाम और एक्सटेंशन लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| string | अंतिम [AbstractPath.separator](/psd/python-net/aspose.gis/abstractpath/) अक्षर के बाद के अक्षर [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) में। यदि<br/>            अंतिम अक्षर [AbstractPath.separator](/psd/python-net/aspose.gis/abstractpath/) है, तो खाली स्ट्रिंग लौटाई जाती है। यदि कोई<br/>            [AbstractPath.separator](/psd/python-net/aspose.gis/abstractpath/) अक्षर [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) में नहीं है, तो [AbstractPath.location](/psd/python-net/aspose.gis/abstractpath/) स्वयं लौटाया जाता है। |


### Method: get_file_name_without_extension() {#get_file_name_without_extension__6}


```
 get_file_name_without_extension() 
```

इस [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) का फ़ाइल नाम, बिना एक्सटेंशन के, लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| string | [AbstractPath.get_file_name()](/psd/python-net/aspose.gis/abstractpath/) द्वारा लौटाई गई स्ट्रिंग, अंतिम अवधि और उसके बाद के सभी अक्षरों को हटाकर। |


### Method: is_file() {#is_file__7}


```
 is_file() 
```

एक मान प्राप्त करता है जो दर्शाता है कि क्या यह पथ किसी मौजूदा फ़ाइल की ओर संकेत करता है जिसे पढ़ने के लिए खोला जा सकता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| bool | <see langword="true" /> यदि स्थान फ़ाइल की ओर संकेत करता है; <see langword="false" /> अन्यथा। |


### Method: list_directory() {#list_directory__8}


```
 list_directory() 
```

यदि यह एक निर्देशिका है, तो इस <c>AbstractPath</c> के अंदर स्थित पथों को लौटाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| System.Collections.Generic.IEnumerable<AbstractPath> | इस <c>AbstractPath</c> के भीतर स्थित पथ। |


### Method: open(access) {#open_access_9}


```
 open(access) 
```

डेटा तक पहुँचने के लिए एक पथ के रूप में खुले स्ट्रीमिंग मल्टी‑फ़ाइल फ़ॉर्मेट्स का एक सेट सारांशित करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| पहुंच | System.IO.FileAccess | स्ट्रीम पर किए जा सकने वाले कार्यों का उपसमुच्चय निर्दिष्ट करता है। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| _io.BufferedRandom | यह या तो   हो सकता है या क्लाइंट द्वारा मूल रूप से पास किया गया स्ट्रीम। |


### Method: with_extension(new_extension) {#with_extension_new_extension_10}


```
 with_extension(new_extension) 
```

फ़ाइल एक्सटेंशन को निर्दिष्ट मान में बदलकर एक नया [AbstractPath](/psd/python-net/aspose.gis/abstractpath/) लौटाता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| new_extension | स्ट्रिंग | एक नया एक्सटेंशन। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | एक नया [AbstractPath](/psd/python-net/aspose.gis/abstractpath/), जो समान निर्देशिका में फ़ाइल की ओर संकेत करता है, लेकिन नया एक्सटेंशन के साथ। |


