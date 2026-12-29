---
title: "MultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "MultiSurface 메서드. 기본 허용오차를 사용하여 이 기하학의 근사 또는 동등한 비곡선 버전을 가져옵니다"
type: docs
weight: 60
url: /ko/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

기본 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### 반환 값

A [`IMultiPolygon`](../../imultipolygon/) 은(는) 이 [`IMultiSurface`](../../imultisurface/)에 근사하거나 동등합니다. 이는 기본 `tolerance` 를 사용한 [`ToLinearGeometry`](../../imultisurface/tolineargeometry/)와 동등합니다. 기본 `tolerance` 값은 이 기하학의 [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)에 따라 달라집니다:  투영된 SRS의 경우 허용오차는 0.001 미터(SRS 단위)  지리적 SRS의 경우 허용오차는 `1e-5`도(SRS 단위)  알 수 없는 SRS의 경우 허용오차는 `1e-5`  적용된 변환에 대한 자세한 내용은 [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) 사양을 참조하십시오.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 이 기하학은 잘못되어 작업을 완료할 수 없습니다. |

### 또 보기

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

지정된 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 허용오차 | Double | `tolerance` 사용합니다. 결과는 곡선 기하학으로부터 `tolerance`보다 적게 떨어지도록 보장되며, 기하학을 선형화하는 데 필요한 점 수가 현재 10000점인 사분면당 최대값을 초과하지 않는 한 보장됩니다. |

### 반환 값

A [`IMultiPolygon`](../../imultipolygon/) 은(는) 이 [`IMultiSurface`](../../imultisurface/)에 근사하거나 동등합니다:  이 객체가 자체적으로 [`IMultiPolygon`](../../imultipolygon/)인 경우 결과는 이 객체와 동일합니다. 이 객체가 [`IMultiPolygon`](../../imultipolygon/)이 아닌 경우 - 모든 표면이 선형화되고 새로운 `IMultiPolygon`이 생성됩니다

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance`이 `0` 이하입니다. |
| InvalidOperationException | 이 기하학은 잘못되어 작업을 완료할 수 없습니다. |

### 또 보기

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)


