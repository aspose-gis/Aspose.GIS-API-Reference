---
title: "क्लास ImageMetadataReader"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader क्लास। कुछ EXIF टैग्स को संपादित करने और जोड़ने के लिए क्लास"
type: docs
weight: 3080
url: /hi/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

कुछ EXIF टैग्स को संपादित करने और जोड़ने के लिए क्लास

```csharp
public class ImageMetadataReader : IDisposable
```

## विधियाँ

| नाम | विवरण |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | EXIF टैग्स के लिए एक रीडर इंस्टेंस बनाता है |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | EXIF टैग्स के लिए एक रीडर इंस्टेंस बनाता है |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | उपभोक्ताओं द्वारा कॉल किया जा सकने वाला Dispose पैटर्न का सार्वजनिक कार्यान्वयन। |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | सभी समर्थित EXIF टैग्स को निकालता है |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | परिवर्तनों को एक अलग स्ट्रीम में सहेजना |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | मूल फ़ाइल परिवर्तन के लिए लॉक होने के कारण नई फ़ाइल में सहेजें |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | परिवर्तनों को एक अलग स्ट्रीम में सहेजना |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | मूल फ़ाइल परिवर्तन के लिए लॉक होने के कारण नई फ़ाइल में सहेजें |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | EXIF Artist टैग को सहेजना, डेटा जोड़ना या ओवरराइट करना। |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | EXIF ImageDescription टैग को सहेजना, डेटा जोड़ना या ओवरराइट करना। |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude और GPSLongitude टैग्स को सहेजना, डेटा जोड़ना या ओवरराइट करना। |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | EXIF ImageWidth और ImageHeight टैग्स को सहेजना, डेटा जोड़ना या ओवरराइट करना। |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | EXIF ModifyDate (DataTime) टैग को सहेजना, डेटा जोड़ना या ओवरराइट करना। |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | यह EXIF टैग Artist को खोजने की कोशिश करता है, यदि टैग नहीं मिला तो यह null लौटाता है |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | यह EXIF टैग ImageDescription को खोजने की कोशिश करता है, यदि टैग नहीं मिला तो यह null लौटाता है |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | यह EXIF टैग सेट GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude को खोजने की कोशिश करता है, यदि टैग मौजूद नहीं हैं तो यह null लौटाता है |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | यह EXIF टैग सेट ImageWidth और ImageHeight को खोजने की कोशिश करता है, यदि टैग मौजूद नहीं हैं तो यह null लौटाता है |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | यह EXIF टैग ModifyDate (DataTime) को खोजने की कोशिश करता है, यदि टैग नहीं मिला तो यह डिफ़ॉल्ट DataTime मान लौटाता है |

### साथ ही देखें

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


