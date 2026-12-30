---
title: "NumericFormat क्लास"
type: docs
weight: 2870
url: /hi/python-net/aspose.gis/numericformat/
---

**Summary:** [NumericFormat](/psd/python-net/aspose.gis/numericformat/) are used to format common numeric types in text.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.NumericFormat

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| round_trip [static] | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | r | एक संख्यात्मक मान को परिवर्तित करने और यह सुनिश्चित करने का प्रयास करता है कि<br/>            स्ट्रिंग को फिर उसी संख्यात्मक मान में वापस पार्स किया जाए। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [flat(significant_digits)](#flat_significant_digits_1) | एक संख्या को वैज्ञानिक नोटेशन के बिना फिक्स्ड-पॉइंट टेक्स्ट में परिवर्तित करता है। |
| [general(precision)](#general_precision_2) | संख्या को फिक्स्ड-पॉइंट या वैज्ञानिक नोटेशन में से अधिक कॉम्पैक्ट रूप में परिवर्तित करता है,<br/>            संख्या के प्रकार और प्रिसीजन स्पेसिफायर की उपस्थिति पर निर्भर करता है। उपयोग करने की सलाह दी जाती है। |


### Method: flat(significant_digits)  [static] {#flat_significant_digits_1}


```
 flat(significant_digits) 
```

एक संख्या को वैज्ञानिक नोटेशन के बिना फिक्स्ड-पॉइंट टेक्स्ट में परिवर्तित करता है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| significant_digits | int | महत्वपूर्ण अंकों की संख्या। अधिकतम उपलब्ध प्रिसीजन "308" है। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | राउंडिंग प्रिसीजन स्पेसिफायर। |


### Method: general(precision)  [static] {#general_precision_2}


```
 general(precision) 
```

संख्या को फिक्स्ड-पॉइंट या वैज्ञानिक नोटेशन में से अधिक कॉम्पैक्ट रूप में परिवर्तित करता है,<br/>            संख्या के प्रकार और प्रिसीजन स्पेसिफायर की उपस्थिति पर निर्भर करता है। उपयोग करने की सलाह दी जाती है।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| precision | int | प्रिसीजन परिणाम स्ट्रिंग में दिखाई देने वाले अधिकतम महत्वपूर्ण अंकों की संख्या को परिभाषित करता है।<br/>            यदि प्रिसीजन शून्य है, तो मान "15" उपयोग किया जाता है। अधिकतम उपलब्ध प्रिसीजन "17" है। |

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | जनरल फ़ॉर्मेट स्पेसिफायर। |


