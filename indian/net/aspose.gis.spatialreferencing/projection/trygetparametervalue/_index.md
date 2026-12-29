---
title: "Projection.TryGetParameterValue"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Projection मेथड। इस प्रोजेक्शन के निर्दिष्ट नाम वाले पैरामीटर को प्राप्त करता है। यदि ऐसा कोई पैरामीटर नहीं है तो null लौटाता है"
type: docs
weight: 60
url: /hi/net/aspose.gis.spatialreferencing/projection/trygetparametervalue/
---
## Projection.TryGetParameterValue method

इस प्रोजेक्शन के निर्दिष्ट नाम वाले पैरामीटर को प्राप्त करता है। यदि ऐसा कोई पैरामीटर नहीं है - तो `null` लौटाता है।

```csharp
public double? TryGetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | पैरामीटर का नाम। |
| type | ParameterType | पैरामीटर का प्रकार। इकाई गुणक को परिभाषित करता है जो लागू किया जाएगा: यदि प्रकार Linear है तो [`LinearParametersUnit`](../linearparametersunit/) लागू होगा और परिणाम मीटर में होगा। यदि प्रकार Angular है तो [`AngularParametersUnit`](../angularparametersunit/) लागू होगा और परिणाम रेडियन में होगा। यदि प्रकार Other है तो पैरामीटर मान को जैसा है वैसा ही लौटाया जाएगा। |

### रिटर्न वैल्यू

निर्दिष्ट नाम वाला पैरामीटर या `null` यदि वह मौजूद नहीं है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | तर्क null है। |

### साथ ही देखें

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


