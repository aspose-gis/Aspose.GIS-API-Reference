---
title: "क्लास Dataset"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Dataset क्लास। एक डेटासेट VectorLayer इंस्टेंस का संग्रह है"
type: docs
weight: 1430
url: /hi/net/aspose.gis/dataset/
---
## Dataset class

एक डेटासेट [`VectorLayer`](../vectorlayer/) इंस्टेंस का संग्रह है।

```csharp
public abstract class Dataset : IDisposable
```

## गुण

| नाम | विवरण |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह डेटासेट वेक्टर लेयर बना सकता है या नहीं। |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | एक मान प्राप्त करता है जो दर्शाता है कि यह डेटासेट वेक्टर लेयर हटा सकता है या नहीं। |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | उस [`Driver`](./driver/) को प्राप्त करता है जिसने इस डेटासेट को इंस्टैंशिएट किया। |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | इस डेटासेट में लेयरों की संख्या प्राप्त करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | एक डेटासेट बनाता है। |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | एक डेटासेट बनाता है। |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | एक डेटासेट बनाता है। |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | एक डेटासेट बनाता है। |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | डेटासेट खोलता है। |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | डेटासेट खोलता है। |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | डेटासेट खोलता है। |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | डेटासेट खोलता है। |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | डेटासेट खोलता है। |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | निर्दिष्ट नाम के साथ एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | निर्दिष्ट नाम के साथ एक नया वेक्टर लेयर बनाता है और उसे जोड़ने के लिए खोलता है। |
| [Dispose](../../aspose.gis/dataset/dispose/)() | `Dataset` द्वारा उपयोग किए गए संसाधनों को मुक्त करता है। |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | निर्दिष्ट नाम वाले लेयर को संपादन के लिए खोलता है। |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | निर्दिष्ट नाम वाले लेयर को संपादन के लिए खोलता है। |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | निर्दिष्ट इंडेक्स पर लेयर का नाम प्राप्त करता है। |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | जाँचें कि वर्तमान डेटासेट में विशिष्ट नाम वाला लेयर है या नहीं |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | निर्दिष्ट नाम वाले लेयर को पढ़ने के लिए खोलता है। |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | निर्दिष्ट इंडेक्स पर लेयर को पढ़ने के लिए खोलता है। |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | निर्दिष्ट नाम वाले वेक्टर लेयर को हटाता है। |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | निर्दिष्ट इंडेक्स पर वेक्टर लेयर को हटाता है। |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | डेटासेट में लेयर का नाम बदलें |

### साथ ही देखें

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


