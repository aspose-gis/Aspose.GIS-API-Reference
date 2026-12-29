---
title: "ImageMetadataReader.GetReader"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "ImageMetadataReader 메서드. EXIF 태그용 리더 인스턴스를 생성합니다"
type: docs
weight: 10
url: /ko/net/aspose.gis.imagemetadata/imagemetadatareader/getreader/
---
## GetReader(string) {#getreader_1}

EXIF 태그용 리더 인스턴스를 생성합니다

```csharp
public static ImageMetadataReader GetReader(string fileName)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| fileName | String | 이미지 파일의 전체 이름. |

### 반환 값

메타데이터 리더 인스턴스

## 비고

이미지 파일은 리더의 Dispose가 실행될 때까지 변경이 금지됩니다.

### 또 보기

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)

---

## GetReader(Stream) {#getreader}

EXIF 태그용 리더 인스턴스를 생성합니다

```csharp
public static ImageMetadataReader GetReader(Stream stream)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 스트림 | 스트림 | 이미지 데이터 소스 스트림 |

### 반환 값

메타데이터 리더 인스턴스

## 비고

리더의 Dispose가 실행될 때까지 소스 스트림을 닫지 않는 것이 중요합니다.

### 또 보기

* class [ImageMetadataReader](../)
* namespace [Aspose.Gis.ImageMetadata](../../imagemetadatareader/)
* assembly [Aspose.GIS](../../../)


