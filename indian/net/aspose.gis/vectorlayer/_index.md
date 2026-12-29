---
title: "क्लास VectorLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.VectorLayer क्लास। एक वेक्टर लेयर का प्रतिनिधित्व करती है। एक वेक्टर लेयर फ़ाइल में संग्रहीत भौगोलिक फीचर्स का संग्रह है।"
type: docs
weight: 5050
url: /hi/net/aspose.gis/vectorlayer/
---
## VectorLayer class

एक वेक्टर लेयर का प्रतिनिधित्व करता है। एक वेक्टर लेयर भौगोलिक फीचर्स का संग्रह है, जो फ़ाइल में संग्रहीत होता है।

```csharp
public abstract class VectorLayer : FeaturesSequence, IDisposable
```

## गुण

| नाम | विवरण |
| --- | --- |
| override [Attributes](../../aspose.gis/vectorlayer/attributes/) { get; } | `VectorLayer` में फीचर्स के लिए कस्टम एट्रिब्यूट्स का संग्रह प्राप्त करता है। |
| virtual [Count](../../aspose.gis/vectorlayer/count/) { get; } | इस लेयर में फीचर्स की संख्या प्राप्त करता है। |
| abstract [Driver](../../aspose.gis/vectorlayer/driver/) { get; } | इस लेयर को इंस्टैंशिएट करने वाले [`Driver`](./driver/) को प्राप्त करता है। |
| abstract [GeometryType](../../aspose.gis/vectorlayer/geometrytype/) { get; } | लेयर के जियोमेट्री का प्रकार प्राप्त करता है। |
| virtual [Item](../../aspose.gis/vectorlayer/item/) { get; } | निर्दिष्ट इंडेक्स पर मौजूद [`Feature`](../feature/) को प्राप्त करता है। |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | इस फीचर अनुक्रम की स्पैशियल रेफ़रेंस सिस्टम प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Create](../../aspose.gis/vectorlayer/create/#create)(AbstractPath, FileDriver) | लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_4)(string, FileDriver) | लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_3)(AbstractPath, FileDriver, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_5)(string, FileDriver, DriverOptions) | लेयर बनाता है और नई फीचर्स जोड़ने के लिए इसे खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_7)(string, FileDriver, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_2)(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| static [Create](../../aspose.gis/vectorlayer/create/#create_6)(string, FileDriver, DriverOptions, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| static [Open](../../aspose.gis/vectorlayer/open/#open)(AbstractPath, FileDriver) | लेयर को पढ़ने के लिए खोलें। |
| static [Open](../../aspose.gis/vectorlayer/open/#open_2)(string, FileDriver) | लेयर को पढ़ने के लिए खोलें। |
| static [Open](../../aspose.gis/vectorlayer/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | लेयर को पढ़ने के लिए खोलें। |
| static [Open](../../aspose.gis/vectorlayer/open/#open_3)(string, FileDriver, DriverOptions) | लेयर को पढ़ने के लिए खोलें। |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add)(Feature) | `VectorLayer` के [`Driver`](./driver/) द्वारा समर्थित होने पर लेयर में नई फीचर जोड़ता है। |
| virtual [Add](../../aspose.gis/vectorlayer/add/#add_1)(Feature, IFeatureStyle) | `VectorLayer` के [`Driver`](./driver/) द्वारा समर्थित होने पर निर्दिष्ट शैली के साथ नई फीचर को लेयर में जोड़ता है। |
| [AsInMemory](../../aspose.gis/vectorlayer/asinmemory/)() | InMemory फ़ॉर्मेट के रूप में लेयर क्लोन बनाएं। |
| [ConstructFeature](../../aspose.gis/vectorlayer/constructfeature/)() | लेयर में नहीं जोड़ते हुए, इस लेयर के एट्रिब्यूट्स संग्रह से मेल खाने वाले एट्रिब्यूट्स के साथ नई फीचर बनाता है। फीचर के डेटा सेट करने के बाद, फीचर को लेयर में जोड़ने के लिए [`Add`](./add/) का उपयोग करें। |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes)(FeaturesSequence) | अन्य `VectorLayer` के एट्रिब्यूट्स को इस में कॉपी करता है। |
| [CopyAttributes](../../aspose.gis/vectorlayer/copyattributes/#copyattributes_1)(FeaturesSequence, IAttributesConverter) | अन्य `VectorLayer` के एट्रिब्यूट्स को इस में कॉपी करता है। |
| [Dispose](../../aspose.gis/vectorlayer/dispose/)() | `VectorLayer` द्वारा उपयोग किए गए संसाधनों को रिलीज़ करता है। |
| override [Equals](../../aspose.gis/vectorlayer/equals/)(object) | निर्धारित करता है कि निर्दिष्ट वस्तु वर्तमान वस्तु के बराबर है या नहीं। |
| virtual [FindIndex](../../aspose.gis/vectorlayer/findindex/)(Func&lt;Feature, bool&gt;) | शर्त के अनुसार एक [`Feature`](../feature/) इंडेक्स की खोज कर रहा है। |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | एक इटरेटर लौटाता है जो संग्रह के माध्यम से पुनरावृति करता है। |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | इस लेयर का स्पैशियल एक्सटेंट प्राप्त करता है। |
| [Join](../../aspose.gis/vectorlayer/join/)(VectorLayer, JoinOptions) | एक लेयर को वर्तमान लेयर से जोड़ता है। |
| [JoinByGeometry](../../aspose.gis/vectorlayer/joinbygeometry/)(VectorLayer, JoinByGeometryOptions) | जियोमेट्री द्वारा एक लेयर को वर्तमान लेयर से जोड़ता है। |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto)(IPoint) | प्रदान किए गए बिंदु के निकटतम फीचर प्राप्त करता है। |
| [NearestTo](../../aspose.gis/vectorlayer/nearestto/#nearestto_1)(double, double) | प्रदान किए गए निर्देशांक के निकटतम फीचर प्राप्त करता है। |
| virtual [RemoveAt](../../aspose.gis/vectorlayer/removeat/)(int) | निर्दिष्ट अनुक्रमणिका पर स्थित [`Feature`](../feature/) को हटाएँ। |
| virtual [ReplaceAt](../../aspose.gis/vectorlayer/replaceat/)(int, Feature) | निर्दिष्ट अनुक्रमणिका पर स्थित [`Feature`](../feature/) को बदलें। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(AbstractPath, FileDriver, SavingOptions) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/)(string, FileDriver, SavingOptions) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | फ़ीचर को ज्यामिति प्रकार के अनुसार विभाजित करता है। |
| virtual [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex)(AbstractPath, string, bool) | फ़िल्टर मेथड्स जैसे [`WhereGreater`](../featuressequence/wheregreater/) में गुण मान के आधार पर फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण के लिए *forceRebuild* का उपयोग करें। |
| [UseAttributesIndex](../../aspose.gis/vectorlayer/useattributesindex/#useattributesindex_1)(string, string, bool) | फ़िल्टर मेथड्स जैसे [`WhereGreater`](../featuressequence/wheregreater/) में गुण मान के आधार पर फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण के लिए *forceRebuild* का उपयोग करें। |
| virtual [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex)(AbstractPath, bool) | फ़िल्टर मेथड्स जैसे [`WhereIntersects`](../featuressequence/whereintersects/) और [`NearestTo`](./nearestto/) में गुण मान के आधार पर फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण के लिए *forceRebuild* का उपयोग करें। |
| [UseSpatialIndex](../../aspose.gis/vectorlayer/usespatialindex/#usespatialindex_1)(string, bool) | फ़िल्टर मेथड्स जैसे [`WhereIntersects`](../featuressequence/whereintersects/) और [`NearestTo`](./nearestto/) में गुण मान के आधार पर फ़िल्टरिंग को तेज़ करने के लिए स्पैशियल इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स पुनर्निर्माण के लिए *forceRebuild* का उपयोग करें। |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | प्रदान किए गए मान के बराबर एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | प्रदान किए गए मान से बड़ा एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | प्रदान किए गए मान से बड़ा या बराबर एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(Extent) | विस्तार के आधार पर फ़ीचर को फ़िल्टर करता है। |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(FeaturesSequence) | अन्य फ़ीचर अनुक्रम में सभी ज्यामितियों के संघ के आधार पर फ़ीचर को फ़िल्टर करता है। |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/)(IGeometry) | प्रदान की गई ज्यामिति के आधार पर फ़ीचर को फ़िल्टर करता है। |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | linq का उपयोग करके चयन मानदंड को एकल क्वेरी में संयोजित करता है। |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | प्रदान किए गए मान के बराबर नहीं एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | null के बराबर नहीं एट्रिब्यूट वाले फ़ीचर का चयन करता है। |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | null के बराबर एट्रिब्यूट वाले फ़ीचर का चयन करता है। |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | सेट किए गए एट्रिब्यूट वाले फ़ीचर का चयन करता है। |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | प्रदान किए गए मान से छोटा एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | प्रदान किए गए मान से छोटा या बराबर एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | जहाँ निर्दिष्ट एट्रिब्यूट सेट नहीं है, ऐसे फ़ीचर का चयन करता है। |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert)(AbstractPath, FileDriver, AbstractPath, FileDriver) | लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें। |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_2)(string, FileDriver, string, FileDriver) | लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें। |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_1)(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) | लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें। |
| static [Convert](../../aspose.gis/vectorlayer/convert/#convert_3)(string, FileDriver, string, FileDriver, ConversionOptions) | लेयर को किसी अलग फ़ॉर्मेट में परिवर्तित करें। |

### साथ ही देखें

* class [FeaturesSequence](../featuressequence/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


