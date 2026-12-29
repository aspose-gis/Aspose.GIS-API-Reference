---
title: "Geometry.Touches"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리와 지정된 지오메트리가 접촉하는지 여부를 결정합니다"
type: docs
weight: 430
url: /ko/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

이 기하와 지정된 기하가 접하는지 여부를 결정합니다.

```csharp
public bool Touches(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 다른 지오메트리와 "공간적으로 접촉"하면. `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬 관점에서 기하 객체가 서로 접촉하는지 테스트합니다. 두 기하 객체가 서로 접촉한다는 것은 최소 하나의 경계점을 공유하지만 내부 점은 공유하지 않을 때입니다. 즉: 두 [`LineString`](../../linestring/)이 끝점을 공유하지만 구간을 공유하지 않을 경우 접촉하고, 두 다각형이 외부 또는 내부 링의 일부를 공유하지만 내부가 겹치지 않을 경우 접촉합니다. 이 메서드는 다음과 동등합니다:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

DE-9IM 및 "spatially touches" 관계에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참조하십시오.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


