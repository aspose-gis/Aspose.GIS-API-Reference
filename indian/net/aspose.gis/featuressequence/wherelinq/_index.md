---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FeaturesSequence मेथड। चयन मानदंडों को linq का उपयोग करके एकल क्वेरी में संयोजित करता है"
type: docs
weight: 110
url: /hi/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

linq का उपयोग करके चयन मानदंड को एकल क्वेरी में संयोजित करता है।

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| filteringPredicate | Func`2 | फ़िल्टरिंग के लिए लैम्ब्डा फ़ंक्शन। |

### रिटर्न वैल्यू

चयन शर्तों को संतुष्ट करने वाले गुण मान वाली विशेषताएँ।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NullReferenceException | यदि बेस क्रम `null` है या प्रेडिकेट `null` है। |

### साथ ही देखें

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


