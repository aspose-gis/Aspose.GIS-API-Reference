---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Dataset 메서드. 지정된 이름의 레이어를 읽기 위해 엽니다"
type: docs
weight: 130
url: /ko/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

지정된 이름의 레이어를 읽기 모드로 엽니다.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 이름 | String | 열 레이어의 이름. |
| 옵션 | DriverOptions | 열기 옵션. |

### 반환 값

읽기 위해 열려 있는 레이어.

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


