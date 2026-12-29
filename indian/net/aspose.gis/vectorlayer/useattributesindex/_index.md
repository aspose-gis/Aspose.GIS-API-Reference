---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "VectorLayer मेथड। एट्रिब्यूट वैल्यू द्वारा फ़िल्टर मेथड्स जैसे WhereGreater में फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स को पुनः बनाने के लिए forceRebuild का उपयोग करें।"
type: docs
weight: 200
url: /hi/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

फ़िल्टर मेथड्स जैसे [`WhereGreater`](../../featuressequence/wheregreater/) में एट्रिब्यूट मान द्वारा फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स को पुनः बनाने के लिए *forceRebuild* का उपयोग करें।

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| indexPath | String | इंडेक्स फ़ाइल का पथ। |
| attributeName | String | इंडेक्स बनाने के लिए एट्रिब्यूट का नाम। |
| forceRebuild | बूलियन | क्या इंडेक्स को पुनः बनाना है, भले ही वह पहले से मौजूद हो। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | परत में इस नाम का एट्रिब्यूट मौजूद नहीं है। |
| IOException | एक I/O त्रुटि हुई। |
| InvalidOperationException | निर्दिष्ट एट्रिब्यूट के लिए इंडेक्स पहले ही इस परत के लिए लोड हो चुका है। |
| [GisException](../../gisexception/) | फ़ाइल मौजूद है और यह Aspose.GIS द्वारा बनाई गई एट्रिब्यूट इंडेक्स फ़ाइल नहीं है। |

### साथ ही देखें

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

फ़िल्टर मेथड्स जैसे [`WhereGreater`](../../featuressequence/wheregreater/) में एट्रिब्यूट मान द्वारा फ़िल्टरिंग को तेज़ करने के लिए एट्रिब्यूट इंडेक्स लोड करता है। यदि इंडेक्स मौजूद नहीं है तो पहले इसे बनाता है। इंडेक्स को पुनः बनाने के लिए *forceRebuild* का उपयोग करें।

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| indexPath | AbstractPath | इंडेक्स फ़ाइल का पथ। |
| attributeName | String | इंडेक्स बनाने के लिए एट्रिब्यूट का नाम। |
| forceRebuild | बूलियन | क्या इंडेक्स को पुनः बनाना है, भले ही वह पहले से मौजूद हो। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | परत में इस नाम का एट्रिब्यूट मौजूद नहीं है। |
| IOException | एक I/O त्रुटि हुई। |
| InvalidOperationException | निर्दिष्ट एट्रिब्यूट के लिए इंडेक्स पहले ही इस परत के लिए लोड हो चुका है। |
| [GisException](../../gisexception/) | फ़ाइल मौजूद है और यह Aspose.GIS द्वारा बनाई गई एट्रिब्यूट इंडेक्स फ़ाइल नहीं है। |

### साथ ही देखें

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


