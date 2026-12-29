---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। इस SpatialReferenceSystem से दूसरे SpatialReferenceSystem तक ट्रांसफ़ॉर्मेशन बनाता है"
type: docs
weight: 180
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

`SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक रूपांतरण बनाता है।

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | एक अन्य `SpatialReferenceSystem`। |

### रिटर्न वैल्यू

इस `SpatialReferenceSystem` से दूसरे `SpatialReferenceSystem` तक ट्रांसफ़ॉर्मेशन।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| NotSupportedException | इस `SpatialReferenceSystem` और तर्क के बीच ट्रांसफ़ॉर्मेशन समर्थित नहीं है। यह तब हो सकता है जब किसी प्रोजेक्शन का समर्थन नहीं है, या सिस्टम में से कोई एक [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) या [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/) है। |
| [TransformationException](../../transformationexception/) | `SpatialReferenceSystem` के भीतर गलत पैरामीटरों के कारण ट्रांसफ़ॉर्मेशन बनाने में विफल रहा। |

### साथ ही देखें

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


