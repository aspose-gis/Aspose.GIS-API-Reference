---
title: "Klasse ImageMetadataReader"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader Klasse. Klasse zum Bearbeiten und Hinzufügen einiger EXIF-Tags"
type: docs
weight: 3080
url: /de/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Klasse zum Bearbeiten und Hinzufügen einiger EXIF-Tags

```csharp
public class ImageMetadataReader : IDisposable
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Erstellt eine Reader-Instanz für EXIF-Tags |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Erstellt eine Reader-Instanz für EXIF-Tags |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Öffentliche Implementierung des Dispose-Musters, aufrufbar durch Verbraucher. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Extrahiert alle unterstützten EXIF-Tags |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Speichert Änderungen in einen separaten Stream |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Speichern in eine neue Datei, da die Originaldatei für Änderungen gesperrt ist |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Speichert Änderungen in einen separaten Stream |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Speichern in eine neue Datei, da die Originaldatei für Änderungen gesperrt ist |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Speichern des EXIF-Artist-Tags, Hinzufügen oder Überschreiben der Daten. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Speichern des EXIF-ImageDescription-Tags, Hinzufügen oder Überschreiben der Daten. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Speichern der EXIF-GPSLatitudeRef-, GPSLongitudeRef-, GPSLatitude- und GPSLongitude-Tags, Hinzufügen oder Überschreiben der Daten. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Speichern der EXIF ImageWidth und ImageHeight tags, Hinzufügen oder Überschreiben der Daten. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Speichern des EXIF ModifyDate (DataTime)-Tags, Hinzufügen oder Überschreiben der Daten. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Es versucht, das EXIF-Tag Artist zu finden; wenn das Tag nicht gefunden wird, gibt es null zurück. |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Es versucht, das EXIF-Tag ImageDescription zu finden; wenn das Tag nicht gefunden wird, gibt es null zurück. |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Es versucht, das EXIF-Set der Tags GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude zu finden; wenn die Tags nicht vorhanden sind, gibt es null zurück. |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Es versucht, das EXIF-Set der Tags ImageWidth und ImageHeight zu finden; wenn die Tags nicht vorhanden sind, gibt es null zurück. |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Es versucht, das EXIF-Tag ModifyDate (DataTime) zu finden; wenn das Tag nicht gefunden wird, gibt es den Standardwert von DataTime zurück. |

### Siehe auch

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


