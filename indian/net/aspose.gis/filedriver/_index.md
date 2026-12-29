---
title: "क्लास FileDriver"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.FileDriver क्लास। एक विशिष्ट फ़ाइल-आधारित फ़ॉर्मेट के लिए ड्राइवर"
type: docs
weight: 1670
url: /hi/net/aspose.gis/filedriver/
---
## FileDriver class

एक विशिष्ट फ़ाइल‑आधारित फ़ॉर्मेट के लिए ड्राइवर।

```csharp
public abstract class FileDriver : Driver
```

## गुण

| नाम | विवरण |
| --- | --- |
| abstract [CanCreateDatasets](../../aspose.gis/filedriver/cancreatedatasets/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर डेटासेट बना सकता है या नहीं। |
| abstract [CanCreateLayers](../../aspose.gis/filedriver/cancreatelayers/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर वेक्टर लेयर बना सकता है या नहीं। |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर डेटासेट खोल सकता है या नहीं। |
| abstract [CanOpenLayers](../../aspose.gis/filedriver/canopenlayers/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर वेक्टर लेयर खोल सकता है या नहीं। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset)(AbstractPath) | एक डेटासेट बनाता है। |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_2)(string) | एक डेटासेट बनाता है। |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_1)(AbstractPath, DriverOptions) | एक डेटासेट बनाता है। |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_3)(string, DriverOptions) | एक डेटासेट बनाता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer)(AbstractPath) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_4)(string) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_1)(AbstractPath, DriverOptions) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_3)(AbstractPath, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_5)(string, DriverOptions) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_7)(string, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| abstract [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_6)(string, DriverOptions, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer)(AbstractPath, DriverOptions) | लेयर को संपादन के लिए खोलता है। |
| [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer_1)(string, DriverOptions) | लेयर को संपादन के लिए खोलता है। |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset)(AbstractPath) | डेटासेट खोलता है। |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_2)(string) | डेटासेट खोलता है। |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_1)(AbstractPath, DriverOptions) | डेटासेट खोलता है। |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_3)(string, DriverOptions) | डेटासेट खोलता है। |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer)(AbstractPath) | लेयर को पढ़ने के लिए खोलता है। |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_2)(string) | लेयर को पढ़ने के लिए खोलता है। |
| abstract [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | लेयर को पढ़ने के लिए खोलता है। |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_3)(string, DriverOptions) | लेयर को पढ़ने के लिए खोलता है। |
| abstract [SupportsSpatialReferenceSystem](../../aspose.gis/filedriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | निर्धारित करता है कि निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं। |

### साथ ही देखें

* class [Driver](../driver/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


