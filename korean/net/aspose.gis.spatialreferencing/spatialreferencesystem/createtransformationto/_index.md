---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "SpatialReferenceSystem 메서드. 이 SpatialReferenceSystem에서 다른 SpatialReferenceSystem으로 변환을 생성합니다"
type: docs
weight: 180
url: /ko/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환을 생성합니다.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | 다른 `SpatialReferenceSystem`. |

### 반환 값

이 `SpatialReferenceSystem`에서 다른 `SpatialReferenceSystem`으로의 변환.

### 예외

| 예외 | 조건 |
| --- | --- |
| NotSupportedException | 이 `SpatialReferenceSystem`와 인수 사이의 변환이 지원되지 않습니다. 이는 투영 중 하나가 지원되지 않거나, 시스템 중 하나가 [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) 또는 [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/)인 경우 발생할 수 있습니다. |
| [TransformationException](../../transformationexception/) | `SpatialReferenceSystem` 내부의 잘못된 매개변수 때문에 변환을 생성하지 못했습니다. |

### 또 보기

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


