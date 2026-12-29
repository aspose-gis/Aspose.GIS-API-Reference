---
title: "클래스 FileDriver"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.FileDriver 클래스. 특정 파일 기반 형식에 대한 드라이버입니다."
type: docs
weight: 1670
url: /ko/net/aspose.gis/filedriver/
---
## FileDriver class

특정 파일 기반 형식에 대한 드라이버.

```csharp
public abstract class FileDriver : Driver
```

## 속성

| 이름 | 설명 |
| --- | --- |
| abstract [CanCreateDatasets](../../aspose.gis/filedriver/cancreatedatasets/) { get; } | 이 드라이버가 데이터세트를 생성할 수 있는지 여부를 나타내는 값을 가져옵니다. |
| abstract [CanCreateLayers](../../aspose.gis/filedriver/cancreatelayers/) { get; } | 이 드라이버가 벡터 레이어를 생성할 수 있는지 여부를 나타내는 값을 가져옵니다. |
| virtual [CanOpenDatasets](../../aspose.gis/filedriver/canopendatasets/) { get; } | 이 드라이버가 데이터세트를 열 수 있는지 여부를 나타내는 값을 가져옵니다. |
| abstract [CanOpenLayers](../../aspose.gis/filedriver/canopenlayers/) { get; } | 이 드라이버가 벡터 레이어를 열 수 있는지 여부를 나타내는 값을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset)(AbstractPath) | 데이터세트를 생성합니다. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_2)(string) | 데이터세트를 생성합니다. |
| virtual [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_1)(AbstractPath, DriverOptions) | 데이터세트를 생성합니다. |
| [CreateDataset](../../aspose.gis/filedriver/createdataset/#createdataset_3)(string, DriverOptions) | 데이터세트를 생성합니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer)(AbstractPath) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_4)(string) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_1)(AbstractPath, DriverOptions) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_3)(AbstractPath, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_5)(string, DriverOptions) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_7)(string, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| abstract [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_2)(AbstractPath, DriverOptions, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| [CreateLayer](../../aspose.gis/filedriver/createlayer/#createlayer_6)(string, DriverOptions, SpatialReferenceSystem) | 레이어를 생성하고 추가를 위해 엽니다. |
| virtual [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer)(AbstractPath, DriverOptions) | 레이어를 편집을 위해 엽니다. |
| [EditLayer](../../aspose.gis/filedriver/editlayer/#editlayer_1)(string, DriverOptions) | 레이어를 편집을 위해 엽니다. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset)(AbstractPath) | 데이터세트를 엽니다. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_2)(string) | 데이터세트를 엽니다. |
| virtual [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_1)(AbstractPath, DriverOptions) | 데이터세트를 엽니다. |
| [OpenDataset](../../aspose.gis/filedriver/opendataset/#opendataset_3)(string, DriverOptions) | 데이터세트를 엽니다. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer)(AbstractPath) | 읽기를 위해 레이어를 엽니다. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_2)(string) | 읽기를 위해 레이어를 엽니다. |
| abstract [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_1)(AbstractPath, DriverOptions) | 읽기를 위해 레이어를 엽니다. |
| [OpenLayer](../../aspose.gis/filedriver/openlayer/#openlayer_3)(string, DriverOptions) | 읽기를 위해 레이어를 엽니다. |
| abstract [SupportsSpatialReferenceSystem](../../aspose.gis/filedriver/supportsspatialreferencesystem/)(SpatialReferenceSystem) | 지정된 공간 참조 시스템이 드라이버에서 지원되는지 여부를 결정합니다. |

### 또 보기

* class [Driver](../driver/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


