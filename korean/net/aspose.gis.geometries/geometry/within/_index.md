---
title: "Geometry.Within"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리가 지정된 범위 내에 있는지 여부를 결정합니다"
type: docs
weight: 450
url: /ko/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

이 기하가 지정된 범위 내에 있는지 여부를 결정합니다.

```csharp
public bool Within(Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| extent | Extent | 해당 범위. |

### 반환 값

`true` 이 지오메트리가 범위 내에 있으면; `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

이 기하가 지정된 기하 내에 있는지 여부를 결정합니다.

```csharp
public bool Within(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 다른 지오메트리 \"spatially within\"인 경우. `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/)이 동일하지 않습니다. 동일한 좌표계로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬 측면에서 한 지오메트리가 다른 지오메트리 내에 있는지를 테스트합니다. 한 지오메트리가 다른 지오메트리 내에 있다는 것은 다른 지오메트리가 해당 지오메트리의 모든 점을 포함하고 지오메트리 내부가 교차할 때입니다. 이 메서드는 다음과 동일합니다:

```csharp
this.Relate(other, "T*F**F***");
```

DE-9IM 및 \"spatially within\" 관계에 대한 자세한 내용은 OpenGIS Simple Features Specification을 참조하십시오.

### 또 보기

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


