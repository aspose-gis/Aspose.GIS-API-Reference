---
title: "Projection.GetParameterValue"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Projection मेथड। इस प्रोजेक्शन के निर्दिष्ट नाम वाले पैरामीटर को प्राप्त करता है"
type: docs
weight: 40
url: /hi/net/aspose.gis.spatialreferencing/projection/getparametervalue/
---
## Projection.GetParameterValue method

इस प्रोजेक्शन के निर्दिष्ट नाम वाले पैरामीटर को प्राप्त करता है।

```csharp
public double GetParameterValue(string name, ParameterType type = ParameterType.Other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | पैरामीटर का नाम। |
| type | ParameterType | पैरामीटर का प्रकार। इकाई गुणक को परिभाषित करता है जो लागू किया जाएगा: यदि प्रकार Linear है तो [`LinearParametersUnit`](../linearparametersunit/) लागू होगा और परिणाम मीटर में होगा। यदि प्रकार Angular है तो [`AngularParametersUnit`](../angularparametersunit/) लागू होगा और परिणाम रेडियन में होगा। यदि प्रकार Other है तो पैरामीटर मान को जैसा है वैसा ही लौटाया जाएगा। |

### रिटर्न वैल्यू

निर्दिष्ट नाम वाला पैरामीटर।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | तर्क null है। |
| InvalidOperationException | इस नाम का कोई पैरामीटर नहीं है। |

### साथ ही देखें

* enum [ParameterType](../../parametertype/)
* class [Projection](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projection/)
* assembly [Aspose.GIS](../../../)


