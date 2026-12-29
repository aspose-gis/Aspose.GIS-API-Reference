---
title: "クラス ImageMetadataReader"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.ImageMetadata.ImageMetadataReader クラス。いくつかの EXIF タグを編集および追加するクラス"
type: docs
weight: 3080
url: /ja/net/aspose.gis.imagemetadata/imagemetadatareader/
---
## ImageMetadataReader class

EXIF タグを編集・追加するクラス

```csharp
public class ImageMetadataReader : IDisposable
```

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader)(Stream) | EXIF タグ用のリーダーインスタンスを作成します |
| static [GetReader](../../aspose.gis.imagemetadata/imagemetadatareader/getreader/#getreader_1)(string) | EXIF タグ用のリーダーインスタンスを作成します |
| [Dispose](../../aspose.gis.imagemetadata/imagemetadatareader/dispose/)() | 利用者が呼び出せる Dispose パターンの公開実装です。 |
| [ReadData](../../aspose.gis.imagemetadata/imagemetadatareader/readdata/)() | サポートされているすべての EXIF タグを抽出します |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save)(Stream) | 変更を別のストリームに保存します |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_2)(string) | 元のファイルが変更ロックされているため、新しいファイルに保存します |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_1)(Stream, ImageFormat) | 変更を別のストリームに保存します |
| [Save](../../aspose.gis.imagemetadata/imagemetadatareader/save/#save_3)(string, ImageFormat) | 元のファイルが変更ロックされているため、新しいファイルに保存します |
| [SetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/setartist/)(string) | EXIF Artist タグを保存し、データを追加または上書きします。 |
| [SetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/setdescription/)(string) | EXIF ImageDescription タグを保存し、データを追加または上書きします。 |
| [SetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/setgeolocation/)(double, double) | EXIF GPSLatitudeRef、GPSLongitudeRef、GPSLatitude、GPSLongitude タグを保存し、データを追加または上書きします。 |
| [SetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/setimagesize/)(int, int) | EXIF ImageWidth と ImageHeight タグを保存し、データを追加または上書きします。 |
| [SetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/setmodifydate/)(DateTime) | EXIF ModifyDate (DataTime) タグを保存し、データを追加または上書きします。 |
| [TryGetArtist](../../aspose.gis.imagemetadata/imagemetadatareader/trygetartist/)(out string) | EXIF タグ Artist を探しますが、タグが見つからない場合は null を返します。 |
| [TryGetDescription](../../aspose.gis.imagemetadata/imagemetadatareader/trygetdescription/)(out string) | EXIF タグ ImageDescription を探しますが、タグが見つからない場合は null を返します。 |
| [TryGetGeoLocation](../../aspose.gis.imagemetadata/imagemetadatareader/trygetgeolocation/)(out GeoLocation) | EXIF のタグセット GPSLatitudeRef、GPSLongitudeRef、GPSLatitude、GPSLongitude を探しますが、タグが存在しない場合は null を返します。 |
| [TryGetImageSize](../../aspose.gis.imagemetadata/imagemetadatareader/trygetimagesize/)(out ImageSize) | EXIF のタグセット ImageWidth と ImageHeight を探しますが、タグが存在しない場合は null を返します。 |
| [TryGetModifyDate](../../aspose.gis.imagemetadata/imagemetadatareader/trygetmodifydate/)(out DateTime) | EXIF タグ ModifyDate（DataTime） を探しますが、タグが見つからない場合はデフォルトの DataTime 値を返します。 |

### 関連項目

* namespace [Aspose.Gis.ImageMetadata](../../aspose.gis.imagemetadata/)
* assembly [Aspose.GIS](../../)


