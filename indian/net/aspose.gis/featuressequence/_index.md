---
title: "क्लास FeaturesSequence"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.FeaturesSequence क्लास। FeaturesSequence वेक्टर फ़ीचर का एक सेट दर्शाता है।"
type: docs
weight: 1660
url: /hi/net/aspose.gis/featuressequence/
---
## FeaturesSequence class

`FeaturesSequence` एक वेक्टर फीचर्स का सेट दर्शाता है।

```csharp
public abstract class FeaturesSequence : IEnumerable<Feature>
```

## गुण

| नाम | विवरण |
| --- | --- |
| abstract [Attributes](../../aspose.gis/featuressequence/attributes/) { get; } | इस [`VectorLayer`](../vectorlayer/) में फीचर्स के लिए कस्टम एट्रिब्यूट्स का संग्रह प्राप्त करता है। |
| abstract [SpatialReferenceSystem](../../aspose.gis/featuressequence/spatialreferencesystem/) { get; } | इस फीचर अनुक्रम की स्पैशियल रेफ़रेंस सिस्टम प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| abstract [GetEnumerator](../../aspose.gis/featuressequence/getenumerator/)() | एक इटरेटर लौटाता है जो संग्रह के माध्यम से पुनरावृति करता है। |
| virtual [GetExtent](../../aspose.gis/featuressequence/getextent/)() | इस लेयर का स्पैशियल एक्सटेंट प्राप्त करता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto)(AbstractPath, FileDriver) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_2)(string, FileDriver) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_1)(AbstractPath, FileDriver, SavingOptions) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SaveTo](../../aspose.gis/featuressequence/saveto/#saveto_3)(string, FileDriver, SavingOptions) | फ़ीचर अनुक्रम को लेयर में सहेजता है। |
| [SplitTo](../../aspose.gis/featuressequence/splitto/)() | फ़ीचर को ज्यामिति प्रकार के अनुसार विभाजित करता है। |
| virtual [WhereEqual&lt;T&gt;](../../aspose.gis/featuressequence/whereequal/)(string, T) | प्रदान किए गए मान के बराबर एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereGreater&lt;T&gt;](../../aspose.gis/featuressequence/wheregreater/)(string, T) | प्रदान किए गए मान से बड़ा एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereGreaterOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheregreaterorequal/)(string, T) | प्रदान किए गए मान से बड़ा या बराबर एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects)(Extent) | विस्तार के आधार पर फ़ीचर को फ़िल्टर करता है। |
| [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_1)(FeaturesSequence) | अन्य फ़ीचर अनुक्रम में सभी ज्यामितियों के संघ के आधार पर फ़ीचर को फ़िल्टर करता है। |
| virtual [WhereIntersects](../../aspose.gis/featuressequence/whereintersects/#whereintersects_2)(IGeometry) | प्रदान की गई ज्यामिति के आधार पर फ़ीचर को फ़िल्टर करता है। |
| virtual [WhereLinq](../../aspose.gis/featuressequence/wherelinq/)(Func&lt;Feature, bool&gt;) | linq का उपयोग करके चयन मानदंड को एकल क्वेरी में संयोजित करता है। |
| virtual [WhereNotEqual&lt;T&gt;](../../aspose.gis/featuressequence/wherenotequal/)(string, T) | प्रदान किए गए मान के बराबर नहीं एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereNotNull](../../aspose.gis/featuressequence/wherenotnull/)(string) | null के बराबर नहीं एट्रिब्यूट वाले फ़ीचर का चयन करता है। |
| virtual [WhereNull](../../aspose.gis/featuressequence/wherenull/)(string) | null के बराबर एट्रिब्यूट वाले फ़ीचर का चयन करता है। |
| virtual [WhereSet](../../aspose.gis/featuressequence/whereset/)(string) | सेट किए गए एट्रिब्यूट वाले फ़ीचर का चयन करता है। |
| virtual [WhereSmaller&lt;T&gt;](../../aspose.gis/featuressequence/wheresmaller/)(string, T) | प्रदान किए गए मान से छोटा एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereSmallerOrEqual&lt;T&gt;](../../aspose.gis/featuressequence/wheresmallerorequal/)(string, T) | प्रदान किए गए मान से छोटा या बराबर एट्रिब्यूट मान वाले फ़ीचर का चयन करता है। |
| virtual [WhereUnset](../../aspose.gis/featuressequence/whereunset/)(string) | जहाँ निर्दिष्ट एट्रिब्यूट सेट नहीं है, ऐसे फ़ीचर का चयन करता है। |

### साथ ही देखें

* class [Feature](../feature/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


