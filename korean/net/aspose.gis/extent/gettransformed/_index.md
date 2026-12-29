---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Extent 메서드. 지정된 SpatialReferenceSystem에 이 범위를 포함하는 새로운 범위를 반환합니다."
type: docs
weight: 150
url: /ko/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

지정된 [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)에 이 범위를 포함하는 새로운 범위를 반환합니다.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) 변환 대상. |

### 반환 값

이 범위를 지정된 SRS로 변환한 결과.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| NotSupportedException | 제공된 SRS로의 변환은 지원되지 않습니다. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | 변환에 실패했습니다. |
| InvalidOperationException | `[`SpatialReferenceSystem`](../spatialreferencesystem/)` 이 범위의 값은 `null`입니다. |

### 또 보기

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


