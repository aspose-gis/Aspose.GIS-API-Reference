---
title: "Klasse ImageMetadataReader"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader klasse. Klasse voor het bewerken en toevoegen van enkele EXIF-tags"
type: docs
weight: 3080
url: /nl/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Klasse voor het bewerken en toevoegen van enkele EXIF-tags

```csharp
public class ImageMetadataReader : IDisposable
```

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Maakt een lezer‑instantie voor EXIF-tags |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Maakt een lezer‑instantie voor EXIF-tags |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Publieke implementatie van het Dispose‑patroon die door consumenten kan worden aangeroepen. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Extraheert alle ondersteunde EXIF-tags |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Wijzigingen opslaan naar een aparte stream |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Opslaan naar een nieuw bestand omdat het originele bestand vergrendeld is voor wijzigingen |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Wijzigingen opslaan naar een aparte stream |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Opslaan naar een nieuw bestand omdat het originele bestand vergrendeld is voor wijzigingen |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Opslaan van de EXIF Artist-tag, toevoegen of overschrijven van de gegevens. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Opslaan van de EXIF ImageDescription-tag, toevoegen of overschrijven van de gegevens. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Opslaan van de EXIF GPSLatitudeRef-, GPSLongitudeRef-, GPSLatitude- en GPSLongitude-tags, toevoegen of overschrijven van de gegevens. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Opslaan van de EXIF ImageWidth- en ImageHeight-tags, toevoegen of overschrijven van de gegevens. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Opslaan van de EXIF ModifyDate (DataTime)-tag, toevoegen of overschrijven van de gegevens. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Het probeert de EXIF-tag Artist te vinden, als de tag niet wordt gevonden, retourneert het null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Het probeert de EXIF-tag ImageDescription te vinden, als de tag niet wordt gevonden, retourneert het null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Het probeert de EXIF-set van tags GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude te vinden, als de tags niet aanwezig zijn, retourneert het null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Het probeert de EXIF-set van tags ImageWidth en ImageHeight te vinden, als de tags niet aanwezig zijn, retourneert het null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Het probeert de EXIF-tag ModifyDate (DataTime) te vinden, als de tag niet wordt gevonden, retourneert het de standaard DataTime-waarde |

### Zie ook

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


