---
title: "클래스 Dataset"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Dataset 클래스. 데이터셋은 VectorLayer 인스턴스들의 컬렉션입니다."
type: docs
weight: 1430
url: /ko/net/aspose.gis/dataset/
---
## Dataset class

데이터셋은 [`VectorLayer`](../vectorlayer/) 인스턴스들의 컬렉션입니다.

```csharp
public abstract class Dataset : IDisposable
```

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [CanCreateLayers](../../aspose.gis/dataset/cancreatelayers/) { get; } | 이 데이터셋이 벡터 레이어를 생성할 수 있는지 여부를 나타내는 값을 가져옵니다. |
| virtual [CanRemoveLayers](../../aspose.gis/dataset/canremovelayers/) { get; } | 이 데이터셋이 벡터 레이어를 제거할 수 있는지 여부를 나타내는 값을 가져옵니다. |
| abstract [Driver](../../aspose.gis/dataset/driver/) { get; } | 이 데이터셋을 인스턴스화한 [`Driver`](./driver/)를 가져옵니다. |
| abstract [LayersCount](../../aspose.gis/dataset/layerscount/) { get; } | 이 데이터셋에 포함된 레이어 수를 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [Create](../../aspose.gis/dataset/create/#create)(AbstractPath, FileDriver) | 데이터세트를 생성합니다. |
| static [Create](../../aspose.gis/dataset/create/#create_2)(string, FileDriver) | 데이터세트를 생성합니다. |
| static [Create](../../aspose.gis/dataset/create/#create_1)(AbstractPath, FileDriver, DriverOptions) | 데이터세트를 생성합니다. |
| static [Create](../../aspose.gis/dataset/create/#create_3)(string, FileDriver, DriverOptions) | 데이터세트를 생성합니다. |
| static [Open](../../aspose.gis/dataset/open/#open)(AbstractPath, FileDriver) | 데이터세트를 엽니다. |
| static [Open](../../aspose.gis/dataset/open/#open_2)(IDbConnection, DatabaseDriver) | 데이터세트를 엽니다. |
| static [Open](../../aspose.gis/dataset/open/#open_3)(string, FileDriver) | 데이터세트를 엽니다. |
| static [Open](../../aspose.gis/dataset/open/#open_1)(AbstractPath, FileDriver, DriverOptions) | 데이터세트를 엽니다. |
| static [Open](../../aspose.gis/dataset/open/#open_4)(string, FileDriver, DriverOptions) | 데이터세트를 엽니다. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer)() | 새로운 벡터 레이어를 생성하고 추가 모드로 엽니다. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_2)(SpatialReferenceSystem) | 새로운 벡터 레이어를 생성하고 추가 모드로 엽니다. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_1)(DriverOptions, SpatialReferenceSystem) | 새로운 벡터 레이어를 생성하고 추가 모드로 엽니다. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_4)(string, SpatialReferenceSystem) | 지정된 이름으로 새로운 벡터 레이어를 생성하고 추가 모드로 엽니다. |
| virtual [CreateLayer](../../aspose.gis/dataset/createlayer/#createlayer_3)(string, DriverOptions, SpatialReferenceSystem) | 지정된 이름으로 새로운 벡터 레이어를 생성하고 추가 모드로 엽니다. |
| [Dispose](../../aspose.gis/dataset/dispose/)() | `Dataset`이 사용한 리소스를 해제합니다. |
| abstract [EditLayer](../../aspose.gis/dataset/editlayer/)(string, DriverOptions, SpatialReferenceSystem) | 지정된 이름의 레이어를 편집 모드로 엽니다. |
| abstract [EditLayerAt](../../aspose.gis/dataset/editlayerat/)(int, DriverOptions, SpatialReferenceSystem) | 지정된 이름의 레이어를 편집 모드로 엽니다. |
| abstract [GetLayerName](../../aspose.gis/dataset/getlayername/)(int) | 지정된 인덱스에 있는 레이어의 이름을 가져옵니다. |
| virtual [HasLayerWithName](../../aspose.gis/dataset/haslayerwithname/)(string) | 현재 데이터셋에 특정 이름의 레이어가 있는지 확인합니다. |
| abstract [OpenLayer](../../aspose.gis/dataset/openlayer/)(string, DriverOptions) | 지정된 이름의 레이어를 읽기 모드로 엽니다. |
| abstract [OpenLayerAt](../../aspose.gis/dataset/openlayerat/)(int, DriverOptions) | 지정된 인덱스의 레이어를 읽기 모드로 엽니다. |
| virtual [RemoveLayer](../../aspose.gis/dataset/removelayer/)(string) | 지정된 이름의 벡터 레이어를 제거합니다. |
| virtual [RemoveLayerAt](../../aspose.gis/dataset/removelayerat/)(int) | 지정된 인덱스의 벡터 레이어를 제거합니다. |
| virtual [RenameLayer](../../aspose.gis/dataset/renamelayer/)(string, string) | 데이터셋에서 레이어 이름 바꾸기 |

### 또 보기

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


