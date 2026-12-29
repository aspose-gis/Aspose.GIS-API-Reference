---
title: "Класс ImageMetadataReader"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.ImageMetadata.ImageMetadataReader. Класс для редактирования и добавления некоторых тегов EXIF"
type: docs
weight: 3080
url: /ru/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Класс для редактирования и добавления некоторых тегов EXIF

```csharp
public class ImageMetadataReader : IDisposable
```

## Методы

| Имя | Описание |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | Создаёт экземпляр считывателя для тегов EXIF |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | Создаёт экземпляр считывателя для тегов EXIF |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Публичная реализация шаблона Dispose, вызываемая потребителями. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Извлекает все поддерживаемые теги EXIF |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Сохранение изменений в отдельный поток |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Сохранить в новый файл, так как оригинальный файл заблокирован для изменений |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Сохранение изменений в отдельный поток |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Сохранить в новый файл, так как оригинальный файл заблокирован для изменений |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | Сохранение тега EXIF Artist, добавление или перезапись данных. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | Сохранение тега EXIF ImageDescription, добавление или перезапись данных. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | Сохранение тегов EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude и GPSLongitude, добавление или перезапись данных. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | Сохранение тегов EXIF ImageWidth и ImageHeight, добавление или перезапись данных. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | Сохранение тега EXIF ModifyDate (DataTime), добавление или перезапись данных. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | Он пытается найти тег EXIF Artist, если тег не найден, он возвращает null |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | Он пытается найти тег EXIF ImageDescription, если тег не найден, он возвращает null |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | Он пытается найти набор тегов EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude, если теги не представлены, он возвращает null |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | Он пытается найти набор тегов EXIF ImageWidth и ImageHeight, если теги не представлены, он возвращает null |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | Он пытается найти тег EXIF ModifyDate (DataTime), если тег не найден, он возвращает значение DataTime по умолчанию |

### См. также

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


