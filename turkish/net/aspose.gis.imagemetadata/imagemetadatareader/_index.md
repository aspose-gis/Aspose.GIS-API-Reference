---
title: "Sınıf ImageMetadataReader"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader sınıf. Bazı EXIF etiketlerini eklemek ve düzenlemek için sınıf"
type: docs
weight: 3080
url: /tr/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

Bazı EXIF etiketlerini düzenlemek ve eklemek için sınıf

```csharp
public class ImageMetadataReader : IDisposable
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | EXIF etiketleri için bir okuyucu örneği oluşturur |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | EXIF etiketleri için bir okuyucu örneği oluşturur |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | Dispose deseninin tüketiciler tarafından çağrılabilir genel uygulanması. |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | Tüm desteklenen EXIF etiketlerini çıkarır |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | Değişiklikleri ayrı bir akışa kaydetme |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | Orijinal dosya değişiklikler için kilitli olduğundan yeni bir dosyaya kaydet |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | Değişiklikleri ayrı bir akışa kaydetme |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | Orijinal dosya değişiklikler için kilitli olduğundan yeni bir dosyaya kaydet |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | EXIF Artist etiketini kaydetme, veriyi ekleme veya üzerine yazma. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | EXIF ImageDescription etiketini kaydetme, veriyi ekleme veya üzerine yazma. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude ve GPSLongitude etiketlerini kaydetme, veriyi ekleme veya üzerine yazma. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | EXIF ImageWidth ve ImageHeight etiketlerini kaydetme, veriyi ekleme veya üzerine yazma. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | EXIF ModifyDate (DataTime) etiketini kaydetme, veriyi ekleme veya üzerine yazma. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | EXIF etiketi Artist'i bulmaya çalışır, etiket bulunamazsa null döndürür |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | EXIF etiketi ImageDescription'ı bulmaya çalışır, etiket bulunamazsa null döndürür |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | EXIF etiket seti GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude'ı bulmaya çalışır, etiketler mevcut değilse null döndürür |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | EXIF etiket seti ImageWidth ve ImageHeight'i bulmaya çalışır, etiketler mevcut değilse null döndürür |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | EXIF etiketi ModifyDate (DataTime)'ı bulmaya çalışır, etiket bulunamazsa varsayılan DataTime değerini döndürür |

### Ayrıca Bakınız

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


