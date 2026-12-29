---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "ImageMetadataReader मेथड। EXIF टैग्स के लिए एक रीडर इंस्टेंस बनाता है"
type: docs
weight: 10
url: /hi/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

EXIF टैग्स के लिए एक रीडर इंस्टेंस बनाता है

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fileName | String | इमेज फ़ाइल का पूरा नाम। |

### रिटर्न वैल्यू

मेटाडेटा रीडर इंस्टेंस

## टिप्पणियाँ

इमेज फ़ाइल को तब तक परिवर्तन के लिए लॉक किया जाएगा जब तक रीडर का Dispose निष्पादित नहीं हो जाता।

### साथ ही देखें

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

EXIF टैग्स के लिए एक रीडर इंस्टेंस बनाता है

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| stream | Stream | इमेज डेटा स्रोत स्ट्रीम |

### रिटर्न वैल्यू

मेटाडेटा रीडर इंस्टेंस

## टिप्पणियाँ

रीडर का Dispose निष्पादित होने तक स्रोत स्ट्रीम को बंद न करना महत्वपूर्ण है।

### साथ ही देखें

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


