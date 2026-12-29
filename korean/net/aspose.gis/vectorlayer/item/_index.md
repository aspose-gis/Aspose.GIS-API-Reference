---
title: "VectorLayer.Item"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 속성. 지정된 인덱스의 Feature를 가져옵니다"
type: docs
weight: 70
url: /ko/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

지정된 인덱스의 [`Feature`](../../feature/)를 가져옵니다.

```csharp
public virtual Feature this[int index] { get; }
```

| 매개변수 | 설명 |
| --- | --- |
| 인덱스 | 피처의 인덱스. |

### Property Value

해당 [`Feature`](../../feature/)입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 레이어가 쓰기 전용으로 열렸을 경우 예외가 발생합니다. |
| ArgumentOutOfRangeException | 인덱스가 범위를 벗어났습니다. |
| [GisException](../../gisexception/) | 파일에서 피처를 읽는 중 오류가 발생했습니다. |
| IOException | I/O 오류가 발생했습니다. |

### 또 보기

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


