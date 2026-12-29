---
title: "클래스 GeoJsonSeqDriver"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Formats.GeoJsonSeq.GeoJsonSeqDriver 클래스. GeoJSON Seq 형식용 드라이버"
type: docs
weight: 1910
url: /ko/net/aspose.gis.formats.geojsonseq/geojsonseqdriver/
---
## GeoJsonSeqDriver class

GeoJSON Seq 형식을 위한 드라이버.

```csharp
public sealed class GeoJsonSeqDriver : FileDriver
```

## 속성

| 이름 | 설명 |
| --- | --- |
| override [CanCreateDatasets](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/cancreatedatasets/) { get; } | 이 드라이버가 데이터세트를 생성할 수 있는지 여부를 나타내는 값을 가져옵니다. |
| override [CanCreateLayers](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/cancreatelayers/) { get; } | 이 드라이버가 벡터 레이어를 생성할 수 있는지 여부를 나타내는 값을 가져옵니다. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | 이 드라이버가 데이터세트를 열 수 있는지 여부를 나타내는 값을 가져옵니다. |
| override [CanOpenLayers](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/canopenlayers/) { get; } | 이 드라이버가 벡터 레이어를 열 수 있는지 여부를 나타내는 값을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath) | 데이터세트를 생성합니다. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string) | 데이터세트를 생성합니다. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/)(AbstractPath, DriverOptions) | 데이터세트를 생성합니다. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/)(string, DriverOptions) | 데이터세트를 생성합니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, DriverOptions) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_3)(AbstractPath, GeoJsonSeqOptions) | 레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(AbstractPath, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_9)(string, GeoJsonSeqOptions) | 레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| override [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | 레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다. |
| [CreateLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/createlayer/#createlayer_4)(AbstractPath, GeoJsonSeqOptions, SpatialReferenceSystem) | 레이어를 생성하고 새로운 피처를 추가하기 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/)(string, DriverOptions, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/)(AbstractPath, DriverOptions) | 레이어를 편집을 위해 엽니다. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/)(string, DriverOptions) | 레이어를 편집을 위해 엽니다. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath) | 데이터세트를 엽니다. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string) | 데이터세트를 엽니다. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/)(AbstractPath, DriverOptions) | 데이터세트를 엽니다. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/)(string, DriverOptions) | 데이터세트를 엽니다. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(AbstractPath) | 읽기를 위해 레이어를 엽니다. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string) | 읽기를 위해 레이어를 엽니다. |
| override [OpenLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | 레이어를 읽기를 위해 엽니다. |
| [OpenLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/openlayer/#openlayer_2)(AbstractPath, GeoJsonSeqOptions) | 레이어를 읽기를 위해 엽니다. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/)(string, DriverOptions) | 읽기를 위해 레이어를 엽니다. |
| [OpenLayer](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/openlayer/#openlayer_5)(string, GeoJsonSeqOptions) | 레이어를 읽기를 위해 엽니다. |
| override [SupportsSpatialReferenceSystem](../../aspose.gis.formats.geojsonseq/geojsonseqdriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | 지정된 공간 참조 시스템이 드라이버에서 지원되는지 여부를 결정합니다. |

### 또 보기

* class [FileDriver](../../aspose.gis/filedriver/)
* namespace [Aspose.Gis.Formats.GeoJsonSeq](../../aspose.gis.formats.geojsonseq/)
* assembly [Aspose.GIS](../../)


