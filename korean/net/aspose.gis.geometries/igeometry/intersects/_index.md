---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IGeometry 메서드. 이 지오메트리가 지정된 범위와 교차하는지 여부를 판단합니다."
type: docs
weight: 270
url: /ko/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

이 기하가 지정된 범위와 교차하는지 여부를 결정합니다.

```csharp
public bool Intersects(Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| extent | Extent | 해당 범위. |

### 반환 값

`true` 이 기하학이 범위와 교차하면; `false` 그렇지 않은 경우.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

이 기하와 지정된 기하가 교차하는지 여부를 결정합니다.

```csharp
public bool Intersects(IGeometry other)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 다른 | IGeometry | 지오메트리 하나. |

### 반환 값

`true` 이 기하학이 "공간적으로 교차" 다른 기하학과 할 경우. `false` 그렇지 않은 경우.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | 지오메트리 중 하나가 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/)의 지오메트리가 동등하지 않습니다. 지오메트리를 동일한 공간 참조 시스템으로 변환하려면 [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/)을 사용할 수 있습니다. |

## 비고

이 메서드는 다음과 동일합니다:

```csharp
!this.Disjoint(other);
```

이는 [`Disjoint`](../disjoint/)의 부정입니다. 자세한 내용은 [`Disjoint`](../disjoint/)을 참조하십시오.

### 또 보기

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


