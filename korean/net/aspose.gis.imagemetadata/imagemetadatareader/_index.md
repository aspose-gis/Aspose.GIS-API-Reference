---
title: "ImageMetadataReader 클래스"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader 클래스. 일부 EXIF 태그를 편집 및 추가하기 위한 클래스"
type: docs
weight: 3080
url: /ko/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

일부 EXIF 태그를 편집하고 추가하기 위한 클래스

```csharp
public class ImageMetadataReader : IDisposable
```

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | EXIF 태그용 리더 인스턴스를 생성합니다 |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | EXIF 태그용 리더 인스턴스를 생성합니다 |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | 소비자가 호출할 수 있는 Dispose 패턴의 공개 구현 |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | 지원되는 모든 EXIF 태그를 추출합니다 |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | 변경 사항을 별도의 스트림에 저장합니다 |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | 원본 파일이 변경에 대해 잠겨 있으므로 새 파일에 저장합니다 |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | 변경 사항을 별도의 스트림에 저장합니다 |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | 원본 파일이 변경에 대해 잠겨 있으므로 새 파일에 저장합니다 |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | EXIF Artist 태그를 저장하고 데이터를 추가하거나 덮어씁니다. |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | EXIF ImageDescription 태그를 저장하고 데이터를 추가하거나 덮어씁니다. |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | EXIF GPSLatitudeRef, GPSLongitudeRef, GPSLatitude 및 GPSLongitude 태그를 저장하고 데이터를 추가하거나 덮어씁니다. |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | EXIF ImageWidth 및 ImageHeight 태그를 저장하고 데이터를 추가하거나 덮어씁니다. |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | EXIF ModifyDate (DataTime) 태그를 저장하고 데이터를 추가하거나 덮어씁니다. |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | EXIF 태그 Artist를 찾으려고 시도하며, 태그를 찾지 못하면 null을 반환합니다. |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | EXIF 태그 ImageDescription을 찾으려고 시도하며, 태그를 찾지 못하면 null을 반환합니다. |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | EXIF 태그 집합 GPSLatitudeRef, GPSLongitudeRef, GPSLatitude, GPSLongitude를 찾으려고 시도하며, 태그가 존재하지 않으면 null을 반환합니다. |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | EXIF 태그 집합 ImageWidth와 ImageHeight를 찾으려고 시도하며, 태그가 존재하지 않으면 null을 반환합니다. |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | EXIF 태그 ModifyDate (DataTime)를 찾으려고 시도하며, 태그를 찾지 못하면 기본 DataTime 값을 반환합니다. |

### 또 보기

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


