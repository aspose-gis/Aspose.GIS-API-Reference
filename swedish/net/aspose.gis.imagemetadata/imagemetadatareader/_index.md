---
title: "Klass ImageMetadataReader"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader-klass. Klass för att redigera och lägga till vissa EXIF-taggar"
type: docs
weight: 3080
url: /sv/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Klass för att redigera och lägga till vissa EXIF‑taggar

```csharp
public class ImageMetadataReader : IDisposable
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Skapar en läsare-instans för EXIF-taggar |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Skapar en läsare-instans för EXIF-taggar |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Offentlig implementation av Dispose-mönstret som kan anropas av konsumenter. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Extraherar alla stödjade EXIF-taggar |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Sparar ändringar till en separat ström |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Spara till en ny fil eftersom den ursprungliga är låst för ändringar |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Sparar ändringar till en separat ström |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Spara till en ny fil eftersom den ursprungliga är låst för ändringar |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Sparar EXIF-taggen Artist, lägger till eller skriver över data. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Sparar EXIF-taggen ImageDescription, lägger till eller skriver över data. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Sparar EXIF-taggarna GPSLatitudeRef, GPSLongitudeRef, GPSLatitude och GPSLongitude, lägger till eller skriver över data. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Sparar EXIF-taggarna ImageWidth och ImageHeight, lägger till eller skriver över data. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Sparar EXIF-taggen ModifyDate (DataTime), lägger till eller skriver över data. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Den försöker hitta EXIF-taggen Artist, om taggen inte hittas returneras null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Den försöker hitta EXIF-taggen ImageDescription, om taggen inte hittas returneras null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Den försöker hitta EXIF‑uppsättningen av taggarna GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, om taggarna inte finns returneras null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Den försöker hitta EXIF‑uppsättningen av taggarna ImageWidth och ImageHeight, om taggarna inte finns returneras null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Den försöker hitta EXIF-taggen ModifyDate (DataTime), om taggen inte hittas returneras standardvärdet för DataTime |

### Se även

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


