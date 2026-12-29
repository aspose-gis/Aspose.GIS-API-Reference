---
title: "IGeometry.Covers"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IGeometry 메서드. 이 기하학이 지정된 기하학을 포함하는지 판단합니다"
type: docs
weight: 150
url: /ko/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

이 지오메트리가 지정된 지오메트리를 포함하는지 여부를 판단합니다.

```csharp
public bool Covers(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 지오메트리가 다른 지오메트리를 "공간적으로 포함"하면. `false` 그렇지 않으면.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/)의 지오메트리가 동등하지 않습니다. 지오메트리를 동일한 공간 참조 시스템으로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 DE-9IM 교차 행렬을 기준으로 한 기하학이 다른 기하학을 포함하는지 테스트합니다. 한 기하학이 다른 기하학을 포함한다는 것은 해당 기하학이 다른 기하학의 모든 점을 포함할 때입니다. 이 메서드는 [`SpatiallyContains`](../spatiallycontains/)와 유사하지만, 내부와 경계점을 구분하지 않기 때문에 `true`를 더 자주 반환합니다. 따라서 기하학 A가 기하학 B의 경계에 위치할 경우, [`SpatiallyContains`](../spatiallycontains/)는 `false`를 반환하지만 이 메서드는 `true`를 반환합니다. 이 메서드는 다음과 동등합니다:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### 또 보기

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


