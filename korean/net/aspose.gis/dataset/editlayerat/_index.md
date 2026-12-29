---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Dataset 메서드. 지정된 이름의 레이어를 편집을 위해 엽니다."
type: docs
weight: 100
url: /ko/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

지정된 이름의 레이어를 편집 모드로 엽니다.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 인덱스 | Int32 | 편집할 레이어의 인덱스. |
| 옵션 | DriverOptions | 열기 옵션. |
| spatialReferenceSystem | SpatialReferenceSystem | 새로운 기하학에 대한 공간 참조 시스템. |

### 반환 값

편집을 위해 레이어가 열렸습니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentException | 지정된 이름의 레이어가 존재하지 않습니다; Options 객체가 이 데이터셋에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentException | Options 객체가 이 데이터셋에 대해 잘못된 유형을 가지고 있습니다. |
| ArgumentNullException | 이름은 `null`입니다. |
| [GisException](../../gisexception/) | 레이어에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


