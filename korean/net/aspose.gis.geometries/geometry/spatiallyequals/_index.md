---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리가 지정된 지오메트리와 공간적으로 동일한지 여부를 결정합니다"
type: docs
weight: 370
url: /ko/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

이 기하가 지정된 기하와 공간적으로 같은지 여부를 결정합니다.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 지정된 지오메트리와 "공간적으로 동일"하면. `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬 측면에서 동등성을 테스트합니다. 구성 요소의 순서(예: 폴리곤의 내부 링 순서), Z 및 M 값에 의존하지 않습니다. 기본적으로 두 지오메트리가 2차원 공간에 투영될 때 동일한 "공간"을 차지하는지를 테스트합니다. 이 메서드는 다음과 동등합니다:

```csharp
this.Relate(other, "T*F**FFF*");
```

DE-9IM에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참조하십시오.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


