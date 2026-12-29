---
title: "क्लास InFileDriver"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Formats.InFile.InFileDriver क्लास। डेटा के साथ काम करने और फ़ाइल में अस्थायी रूप से सहेजने के लिए एक ड्राइवर"
type: docs
weight: 1990
url: /hi/net/aspose.gis.formats.infile/infiledriver/
---
## InFileDriver class

डेटा के साथ काम करने और फ़ाइल में अस्थायी रूप से सहेजने के लिए एक ड्राइवर।

```csharp
public sealed class InFileDriver : FileDriver
```

## गुण

| नाम | विवरण |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.infile/infiledriver/cancreatedatasets/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर डेटासेट बना सकता है या नहीं। |
| override [CanCreateLayers](../../aspose.gis.formats.infile/infiledriver/cancreatelayers/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर वेक्टर लेयर बना सकता है या नहीं। |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर डेटासेट खोल सकता है या नहीं। |
| override [CanOpenLayers](../../aspose.gis.formats.infile/infiledriver/canopenlayers/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह ड्राइवर वेक्टर लेयर खोल सकता है या नहीं। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | एक डेटासेट बनाता है। |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | एक डेटासेट बनाता है। |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | एक डेटासेट बनाता है। |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | एक डेटासेट बनाता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_3)(AbstractPath, InFileOptions) | एक लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_9)(string, InFileOptions) | एक लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| override [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | एक लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis.formats.infile/infiledriver/createlayer/#createlayer_4)(AbstractPath, InFileOptions, SpatialReferenceSystem) | एक लेयर बनाता है और नई विशेषताएँ जोड़ने के लिए खोलता है। |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | लेयर को संपादन के लिए खोलता है। |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | लेयर को संपादन के लिए खोलता है। |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | डेटासेट खोलता है। |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | डेटासेट खोलता है। |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | डेटासेट खोलता है। |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | डेटासेट खोलता है। |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | लेयर को पढ़ने के लिए खोलता है। |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | लेयर को पढ़ने के लिए खोलता है। |
| override [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | लेयर को पढ़ने के लिए खोलता है। |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_2)(AbstractPath, InFileOptions) | लेयर को पढ़ने के लिए खोलता है। |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | लेयर को पढ़ने के लिए खोलता है। |
| [OpenLayer](../../aspose.gis.formats.infile/infiledriver/openlayer/#openlayer_5)(string, InFileOptions) | लेयर को पढ़ने के लिए खोलता है। |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.infile/infiledriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | निर्धारित करता है कि निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं। |

### साथ ही देखें

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)


