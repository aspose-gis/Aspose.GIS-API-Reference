---
title: "क्लास RasterLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.Raster.RasterLayer क्लास। एक रास्टर लेयर का प्रतिनिधित्व करता है"
type: docs
weight: 3830
url: /hi/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

रास्टर लेयर का प्रतिनिधित्व करता है।

```csharp
public abstract class RasterLayer : IDisposable
```

## गुण

| नाम | विवरण |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | रास्टर लेयर में बैंडों की संख्या प्राप्त करता है। |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | रास्टर की सीमाएँ प्राप्त करता है। |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | रास्टर के सेल या पिक्सेल आकार को प्राप्त करता है। |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | इस लेयर को इंस्टैंशिएट करने वाले [`Driver`](./driver/) को प्राप्त करता है। |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | रास्टर की ऊँचाई पिक्सेल में प्राप्त करता है। इसे पंक्तियों की गिनती के रूप में भी जाना जाता है। |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | रास्टर के बैकग्राउंड या 'नो डेटा' को दर्शाने वाले मान प्राप्त करता है। |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | रास्टर का स्पैशियल रेफ़रेंस सिस्टम प्राप्त करता है। यदि अज्ञात हो तो यह `null` हो सकता है। |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | रास्टर के ऊपरी बाएँ कोने का x-निर्देशांक प्राप्त करता है। |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | रास्टर के ऊपरी बाएँ कोने का y-निर्देशांक प्राप्त करता है। |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | रास्टर की चौड़ाई पिक्सेल में प्राप्त करता है। इसे कॉलम की गिनती के रूप में भी जाना जाता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | बैंड मास्क का उपयोग करके रास्टर लेयर को क्रॉप करता है। |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | शेप फ़ॉर्म (और बैंड मास्क) का उपयोग करके रास्टर लेयर को क्रॉप करता है। |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | `RasterLayer` द्वारा उपयोग किए गए संसाधनों को मुक्त करता है। |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | निर्दिष्ट इंडेक्स द्वारा एक बैंड प्राप्त करता है। |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | इस लेयर का स्पैशियल विस्तार गणना करता है। |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | निर्दिष्ट कॉलम और पंक्ति को स्पैशियल निर्देशांक में परिवर्तित करता है। |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | गणना करता है सारांश सांख्यिकी जिसमें गणना, योग, औसत, न्यूनतम, अधिकतम शामिल हैं। |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | निर्दिष्ट सेल में मान पढ़ता है। |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | निर्दिष्ट ब्लॉक में मानों को 1-आयामी ऐरे के रूप में पढ़ता है। |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | एक अभिव्यक्ति में बैंड मानों को पढ़ता और प्रोसेस करता है। |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | वर्तमान वस्तु का प्रतिनिधित्व करने वाली स्ट्रिंग लौटाता है। |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | रास्टर लेयर को किसी अन्य में वॉर्प करता है। |

### साथ ही देखें

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


