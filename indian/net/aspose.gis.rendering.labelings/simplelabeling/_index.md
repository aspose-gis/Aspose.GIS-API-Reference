---
title: "क्लास SimpleLabeling"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Rendering.Labelings.SimpleLabeling क्लास। एक सरल लेबलिंग प्रत्येक फीचर पर लेबल रखती है"
type: docs
weight: 4150
url: /hi/net/aspose.gis.rendering.labelings/simplelabeling/
---
## SimpleLabeling class

एक सरल लेबलिंग हर फीचर पर लेबल रखती है।

```csharp
public class SimpleLabeling : Labeling
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [SimpleLabeling](simplelabeling/#constructor)() | `SimpleLabeling` क्लास का नया उदाहरण प्रारंभ करता है। |
| [SimpleLabeling](simplelabeling/#constructor_1)(SimpleLabeling) | `SimpleLabeling` क्लास का नया उदाहरण प्रारंभ करता है। |
| [SimpleLabeling](simplelabeling/#constructor_2)(string) | `SimpleLabeling` क्लास का नया उदाहरण प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [FeatureBasedConfiguration](../../aspose.gis.rendering.labelings/simplelabeling/featurebasedconfiguration/) { get; set; } | एक कॉलबैक जो फीचर को संभालने से पहले इस लेबलिंग को कॉन्फ़िगर करने के लिए उपयोग किया जाता है। |
| [FontColor](../../aspose.gis.rendering.labelings/simplelabeling/fontcolor/) { get; set; } | पाठ का रंग निर्धारित करता है। |
| [FontFamily](../../aspose.gis.rendering.labelings/simplelabeling/fontfamily/) { get; set; } | पाठ को रेंडर करने के लिए उपयोग किया जाने वाला फ़ॉन्ट फ़ैमिली। डिफ़ॉल्ट सिस्टम-निर्भर मान है। |
| [FontSize](../../aspose.gis.rendering.labelings/simplelabeling/fontsize/) { get; set; } | पाठ का आकार। |
| [FontStyle](../../aspose.gis.rendering.labelings/simplelabeling/fontstyle/) { get; set; } | पाठ पर लागू करने के लिए शैली। |
| [GeometryExpression](../../aspose.gis.rendering.labelings/simplelabeling/geometryexpression/) { get; set; } | लेबलिंग के लिए संशोधित एक ज्यामिति के साथ फीचर ज्यामिति को बदलने का तरीका प्रदान करता है। यह कॉलबैक पहले [`FeatureBasedConfiguration`](./featurebasedconfiguration/) के बाद बुलाया जाता है। डिफ़ॉल्ट `null` है (फीचर ज्यामिति को जैसा है वैसा उपयोग करें)। |
| [HaloColor](../../aspose.gis.rendering.labelings/simplelabeling/halocolor/) { get; set; } | पाठ के चारों ओर हॉलो (स्ट्रोक) का रंग। |
| [HaloSize](../../aspose.gis.rendering.labelings/simplelabeling/halosize/) { get; set; } | पाठ के चारों ओर हॉलो (स्ट्रोक) का आकार। |
| [LabelAttribute](../../aspose.gis.rendering.labelings/simplelabeling/labelattribute/) { get; set; } | लेबलों के स्रोत के रूप में उपयोग करने के लिए गुण का नाम। यदि [`LabelExpression`](./labelexpression/) सेट है तो इसे अनदेखा किया जाता है। रेंडरिंग से पहले या तो [`LabelAttribute`](./labelattribute/) या [`LabelExpression`](./labelexpression/) सेट होना चाहिए; अन्यथा InvalidOperationException फेंका जाता है। |
| [LabelExpression](../../aspose.gis.rendering.labelings/simplelabeling/labelexpression/) { get; set; } | लेबल पाठ को अनुकूलित और स्वरूपित करने का तरीका प्रदान करता है। यदि सेट किया गया है, तो यह [`LabelAttribute`](./labelattribute/) को ओवरराइड करता है। रेंडरिंग से पहले या तो [`LabelAttribute`](./labelattribute/) या [`LabelExpression`](./labelexpression/) सेट होना चाहिए; अन्यथा InvalidOperationException फेंका जाता है। |
| [MultipartMode](../../aspose.gis.rendering.labelings/simplelabeling/multipartmode/) { get; set; } | मल्टीपार्ट ज्यामितियों के लिए रेंडरिंग व्यवहार निर्धारित करता है। डिफ़ॉल्ट All है। |
| [Placement](../../aspose.gis.rendering.labelings/simplelabeling/placement/) { get; set; } | लेबल प्लेसमेंट निर्धारित करता है कि लेबल फीचर की ज्यामितियों के सापेक्ष कैसे रखे जाते हैं। |
| [Priority](../../aspose.gis.rendering.labelings/simplelabeling/priority/) { get; set; } | यदि यह लेबल किसी अन्य लेबल के साथ ओवरलैप करता है तो इसकी प्राथमिकता दर्शाता है। कम प्राथमिकता वाला लेबल रेंडर नहीं किया जाता। डिफ़ॉल्ट 1000 है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Clone](../../aspose.gis.rendering.labelings/simplelabeling/clone/)() | इस उदाहरण की प्रतिलिपि बनाता है। |

### साथ ही देखें

* class [Labeling](../labeling/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


