---
title: "Geometry.SpatiallyContains"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 기하학이 지정된 기하학을 공간적으로 포함하는지 여부를 결정합니다."
type: docs
weight: 360
url: /ko/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

이 기하가 지정된 기하를 공간적으로 포함하는지 여부를 결정합니다.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 기하학이 다른 기하학을 \"spatially contains\" 하는 경우. `false` 그 외의 경우.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 매트릭스 관점에서 한 기하학이 다른 기하학을 포함하는지 테스트합니다. 이 메서드는 다음과 동일합니다:

```csharp
other.Within(this);
```

### 또 보기

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


