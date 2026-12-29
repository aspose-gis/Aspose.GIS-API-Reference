---
title: "क्लास ProjectedSpatialReferenceSystemParameters"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters क्लास। प्रोजेक्टेड SRS बनाने के लिए पैरामीटर। कुछ पैरामीटरों के डिफ़ॉल्ट मान होते हैं। कुछ पैरामीटरों के उचित डिफ़ॉल्ट मान होते हैं इसलिए आपको केवल उन्हें असाइन करने की आवश्यकता नहीं है। यदि आप उन पैरामीटरों को null असाइन करते हैं तो डिफ़ॉल्ट मान उपयोग किया जाएगा। ProjectionMethodName और Base के पास डिफ़ॉल्ट मान नहीं होते, आपको इन प्रॉपर्टीज़ को कोई non null मान असाइन करना होगा।"
type: docs
weight: 4680
url: /hi/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

प्रोजेक्टेड SRS बनाने के लिए पैरामीटर। कुछ पैरामीटरों के डिफ़ॉल्ट मान होते हैं। कुछ पैरामीटरों के उचित डिफ़ॉल्ट मान होते हैं, इसलिए आपको केवल उन्हें असाइन करने की जरूरत नहीं है। यदि आप उन पैरामीटरों को `null` असाइन करते हैं, तो डिफ़ॉल्ट मान उपयोग किया जाएगा। [`ProjectionMethodName`](./projectionmethodname/) और [`Base`](./base/) के पास डिफ़ॉल्ट नहीं हैं - आपको इन प्रॉपर्टीज़ को कोई non `null` मान असाइन करना होगा।

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | नया इंस्टेंस बनाता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | अक्षों का क्रम। डिफ़ॉल्ट XY है। |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | बेस जियोग्राफिक SRS (SRS जिस पर प्रोजेक्शन लागू किया जाता है)। वैध SRS बनाने के लिए आपको इस प्रॉपर्टी को `null` नहीं होने वाला मान सेट करना अनिवार्य है, इस प्रॉपर्टी का कोई डिफ़ॉल्ट नहीं है। |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | इस SRS में उपयोग की जाने वाली इकाइयाँ। डिफ़ॉल्ट [`Meter`](../unit/meter/) है। |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | प्रोजेक्टेड SRS का नाम। डिफ़ॉल्ट "Unnamed" है। |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | प्रोजेक्शन मेथड का पहचानकर्ता। कोई डिफ़ॉल्ट मान नहीं है, आप इस पैरामीटर को `null` नहीं होने वाला मान सेट कर सकते हैं, यदि आप प्रोजेक्शन से पहचानकर्ता संलग्न करना चाहते हैं। यदि आप ऐसा करते हैं - तो यह आपके ऊपर है कि पहचानकर्ता लगातार प्रोजेक्शन मेथड नाम में हो (प्रॉपर्टी सेट करने पर प्रोजेक्शन मेथड नाम नहीं बदलेगा)। |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | प्रोजेक्शन मेथड का नाम। कोई डिफ़ॉल्ट नहीं है और आपको इस पैरामीटर को `null` नहीं होने वाला मान सेट करना अनिवार्य है, क्योंकि बिना प्रोजेक्शन नाम के प्रोजेक्टेड SRS बेकार है। |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | X (क्षैतिज) आयाम को वर्णित करने वाला अक्ष। डिफ़ॉल्ट पूर्व दिशा वाला अक्ष है। |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Y (ऊर्ध्वाधर) आयाम को वर्णित करने वाला अक्ष। डिफ़ॉल्ट उत्तर दिशा वाला अक्ष है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | इस SRS में प्रोजेक्शन पैरामीटर जोड़ता है। यदि ऐसे नाम का पैरामीटर पहले ही जोड़ा गया है - तो उसे अपडेट करें। |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | निर्दिष्ट नाम वाले प्रोजेक्शन पैरामीटर को प्राप्त करता है। |

### साथ ही देखें

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


