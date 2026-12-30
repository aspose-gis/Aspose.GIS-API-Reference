---
title: "SimpleLabeling क्लास"
type: docs
weight: 80
url: /hi/python-net/aspose.gis.rendering.labelings/simplelabeling/
---

**Summary:** A simple labeling places label on every feature.

**Module:** [aspose.gis.rendering.labelings](/psd/python-net/aspose.gis.rendering.labelings/)

**Full Name:** aspose.gis.rendering.labelings.SimpleLabeling

**Inheritance:** Labeling

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [SimpleLabeling()](#SimpleLabeling__1) | नया उदाहरण प्रारंभ करता है [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) क्लास का। |
| [SimpleLabeling(label_attribute)](#SimpleLabeling_label_attribute_2) | नया उदाहरण प्रारंभ करता है [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) क्लास का। |
| [SimpleLabeling(other)](#SimpleLabeling_other_3) | नया उदाहरण प्रारंभ करता है [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) क्लास का। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| font_color | System.Drawing.Color | r/w | पाठ का रंग निर्धारित करता है। |
| font_family | स्ट्रिंग | r/w | पाठ को रेंडर करने के लिए उपयोग किया जाने वाला फ़ॉन्ट परिवार। डिफ़ॉल्ट सिस्टम पर निर्भर मान है। |
| font_size | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | पाठ का आकार। |
| font_style | [FontStyle](/psd/python-net/aspose.gis.rendering.labelings/fontstyle) | r/w | पाठ पर लागू करने की शैली। |
| halo_color | System.Drawing.Color | r/w | पाठ के चारों ओर हॉलो (स्ट्रोक) का रंग। |
| halo_size | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | पाठ के चारों ओर हॉलो (स्ट्रोक) का आकार। |
| label_attribute | string | r/w | लेबलों के स्रोत के रूप में उपयोग करने के लिए गुणधर्म नाम। यदि [None](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) सेट किया गया है तो इसे अनदेखा किया जाता है।<br/>            रेंडरिंग से पहले या तो [SimpleLabeling.label_attribute](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) या [None](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) सेट होना चाहिए;<br/>            अन्यथा InvalidOperationException फेंका जाता है। |
| multipart_mode | [MultipartMode](/psd/python-net/aspose.gis.rendering.labelings/multipartmode) | r/w | मल्टीपार्ट ज्यामितियों के लिए रेंडरिंग व्यवहार निर्दिष्ट करता है। डिफ़ॉल्ट है [MultipartMode.ALL](/psd/python-net/aspose.gis.rendering.labelings/multipartmode/). |
| null [static] | [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling) | r | एक इंस्टेंस प्राप्त करता है [NullLabeling](/psd/python-net/aspose.gis.rendering.labelings/nulllabeling/) का। |
| placement | [LabelPlacement](/psd/python-net/aspose.gis.rendering.labelings/labelplacement) | r/w | लेबल प्लेसमेंट यह निर्दिष्ट करता है कि लेबल फीचर की ज्यामितियों के सापेक्ष कैसे रखे जाते हैं। |
| priority | int | r/w | यदि यह लेबल किसी अन्य लेबल के साथ ओवरलैप करता है तो इसकी प्राथमिकता दर्शाता है। कम प्राथमिकता वाला लेबल रेंडर नहीं किया जाता।<br/>            डिफ़ॉल्ट 1000 है। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [clone()](#clone__1) | इस उदाहरण की प्रतिलिपि बनाता है। |


### Constructor: SimpleLabeling() {#SimpleLabeling__1}


```
 SimpleLabeling() 
```

नया उदाहरण प्रारंभ करता है [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) क्लास का।

### Constructor: SimpleLabeling(label_attribute) {#SimpleLabeling_label_attribute_2}


```
 SimpleLabeling(label_attribute) 
```

नया उदाहरण प्रारंभ करता है [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| label_attribute | स्ट्रिंग | लेबल्स के स्रोत के रूप में उपयोग करने के लिए गुण का नाम। |

### Constructor: SimpleLabeling(other) {#SimpleLabeling_other_3}


```
 SimpleLabeling(other) 
```

नया उदाहरण प्रारंभ करता है [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| other | [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling) | अन्य [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling/) से डेटा कॉपी करने के लिए। |

### Method: clone() {#clone__1}


```
 clone() 
```

इस उदाहरण की प्रतिलिपि बनाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [SimpleLabeling](/psd/python-net/aspose.gis.rendering.labelings/simplelabeling) | इस इंस्टेंस की एक क्लोन। |


