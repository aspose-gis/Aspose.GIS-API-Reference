---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "ImageMetadataReader メソッド。EXIF タグ用のリーダーインスタンスを作成する"
type: docs
weight: 10
url: /ja/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

EXIF タグ用のリーダーインスタンスを作成します

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| fileName | String | 画像ファイルの完全な名前。 |

### 戻り値

メタデータリーダーのインスタンス

## 備考

リーダーの Dispose が実行されるまで、画像ファイルは変更できないようにロックされます。

### 関連項目

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

EXIF タグ用のリーダーインスタンスを作成します

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| stream | Stream | 画像データソースストリーム |

### 戻り値

メタデータリーダーのインスタンス

## 備考

リーダーの Dispose が実行されるまで、ソースストリームを閉じないことが重要です。

### 関連項目

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


