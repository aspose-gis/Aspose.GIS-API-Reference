---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리가 지정된 지오메트와 겹치는지 여부를 판단합니다."
type: docs
weight: 290
url: /ko/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

이 기하가 지정된 기하와 겹치는지 여부를 결정합니다.

```csharp
public bool Overlaps(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 다른 지오메트리와 "spatially overlaps"인 경우 반환됩니다. 그렇지 않으면 `false`를 반환합니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬 관점에서 지오메트리들이 겹치는지 테스트합니다. 두 지오메트리가 겹친다는 것은 일부 내부 점은 공유하지만 모든 내부 점은 공유하지 않으며, 두 지오메트리의 교차 결과가 원래 지오메트리와 동일한 차원을 가질 때입니다. 두 Point 지오메트리 또는 두 Surface 지오메트리의 경우 이 메서드는 다음과 동일합니다:

```csharp
this.Relate(other, "T*T***T**");
```

두 Line 지오메트리의 경우 이 메서드는 다음과 동일합니다:

```csharp
this.Relate(other, "1*T***T**");
```

차원이 동일하지 않은 두 지오메트리([`Dimension`](../../igeometry/dimension/)가 다름)에서는 이 메서드가 항상 `false`를 반환합니다. DE-9IM 및 "spatially overlaps" 관계에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참고하십시오.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


