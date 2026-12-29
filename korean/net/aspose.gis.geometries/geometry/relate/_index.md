---
title: "Geometry.Relate"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리와 지정된 지오메트리의 DE9IM 교차 행렬이 제공된 패턴과 일치하는지 판단합니다."
type: docs
weight: 300
url: /ko/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

이 기하와 지정된 기하의 DE-9IM 교차 행렬이 제공된 패턴과 일치하는지 여부를 결정합니다.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |
| intersectionPatternMatrix | String | 일치시킬 패턴. 길이가 9인 문자열이어야 합니다. 문자열의 각 문자는 교차의 예상 차원을 나타냅니다: character 0 - 두 지오메트리 내부 사이. character 1 - 이 지오메트리 내부와 다른 지오메트리 경계 사이. character 2 - 이 지오메트리 내부와 다른 지오메트리 외부 사이. character 3 - 이 지오메트리 경계와 다른 지오메트리 내부 사이. character 4 - 두 지오메트리 경계 사이. character 5 - 이 지오메트리 경계와 다른 지오메트리 외부 사이. character 6 - 이 지오메트리 외부와 다른 지오메트리 내부 사이. character 7 - 이 지오메트리 외부와 다른 지오메트리 경계 사이. character 8 - 두 지오메트리 외부 사이. 각 문자에 가능한 값은: * - 모든 값;F - 교차 없음;T - 교차 있음;0 - 점 교차 (예: 공유 점);1 - 선 교차 (예: 공유 선분);2 - 면 교차 (예: 공유 다각형 부분); 예를 들어, 교차 패턴 "F0*******"은 지오메트리 내부 사이에 교차가 없어야 하고 경계 사이의 교차는 점이어야 함을 의미합니다. 교차 행렬 패턴에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참조하십시오. |

### 반환 값

`true` 이 교차 행렬이 패턴과 일치하면; `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | *other* 은 `null` 입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬을 구축하고 패턴과 일치시킵니다. DE-9IM 교차 행렬에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참조하십시오.

## 예제

다음 코드:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

지오메트리가 공간적으로 동일한지 감지합니다.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


