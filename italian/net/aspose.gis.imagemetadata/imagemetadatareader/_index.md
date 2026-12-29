---
title: "Classe ImageMetadataReader"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.ImageMetadata.ImageMetadataReader. Classe per modificare e aggiungere alcuni tag EXIF"
type: docs
weight: 3080
url: /it/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Classe per modificare e aggiungere alcuni tag EXIF

```csharp
public class ImageMetadataReader : IDisposable
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Crea un'istanza del lettore per i tag EXIF |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Crea un'istanza del lettore per i tag EXIF |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Implementazione pubblica del pattern Dispose chiamabile dai consumatori. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Estrae tutti i tag EXIF supportati |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Salvataggio delle modifiche in un flusso separato |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Salva in un nuovo file poiché quello originale è bloccato per le modifiche |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Salvataggio delle modifiche in un flusso separato |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Salva in un nuovo file poiché quello originale è bloccato per le modifiche |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Salvataggio del tag EXIF Artist, aggiungendo o sovrascrivendo i dati. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Salvataggio del tag EXIF ImageDescription, aggiungendo o sovrascrivendo i dati. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Salvataggio dei tag EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude e GPSLongitude, aggiungendo o sovrascrivendo i dati. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Salvataggio dei tag EXIF ImageWidth e ImageHeight, aggiungendo o sovrascrivendo i dati. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Salvataggio del tag EXIF ModifyDate (DataTime), aggiungendo o sovrascrivendo i dati. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Cerca di trovare il tag EXIF Artist, se il tag non viene trovato restituisce null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Cerca di trovare il tag EXIF ImageDescription, se il tag non viene trovato restituisce null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Cerca di trovare il set di tag EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, se i tag non sono presenti restituisce null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Cerca di trovare il set di tag EXIF ImageWidth e ImageHeight, se i tag non sono presenti restituisce null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Cerca di trovare il tag EXIF ModifyDate (DataTime), se il tag non viene trovato restituisce il valore predefinito di DataTime |

### Vedi anche

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


