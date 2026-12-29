---
title: "IGeometry.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IGeometry 메서드. 기본 허용오차를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다."
type: docs
weight: 350
url: /ko/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

기본 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다.

```csharp
public IGeometry ToLinearGeometry()
```

### 반환 값

곡선 지오메트리가 없는 지오메트리. 이는 기본 `tolerance`를 사용한 `ToLinearGeometry`와 동일합니다. 기본 `tolerance`는 이 지오메트리의 [`SpatialReferenceSystem`](../spatialreferencesystem/)에 의해 정의됩니다:  투영된 SRS의 경우 허용오차는 0.001 미터(SRS 단위)  지리적 SRS의 경우 허용오차는 `1e-5`도(SRS 단위)  알 수 없는 SRS의 경우 허용오차는 `1e-5`  적용되는 변환에 대한 자세한 내용은 `ToLinearGeometry` 사양을 참조하십시오.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 이 기하학은 잘못되어 작업을 완료할 수 없습니다. |

### 또 보기

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

지정된 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 허용오차 | Double | `tolerance`를 사용합니다. 결과는 곡선 기하학으로부터 `tolerance`보다 작은 거리로 보장되며, 기하학을 선형화하는 데 필요한 점 수가 현재 10000점인 사분면당 최대값을 초과하지 않는 한 보장됩니다. |

### 반환 값

곡선 지오메트리가 없는 지오메트리. 다음 변환이 적용됩니다: CircularStrings는 지정된 *tolerance*와 함께 선형화되어 LineStrings로 변환되고, CompoundCurves는 `LineString`s 로 결합되며, CurvePolygons는 폴리곤으로 변환되고, MultiCurves는 MultiLineStrings 로 변환되며, MultiSurfaces는 MultiPolygons 로 변환됩니다. 결과적으로 출력 지오메트리의 [`HasCurveGeometry`](../hascurvegeometry/)는 `false` 입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance`이 `0` 이하입니다. |
| InvalidOperationException | 이 기하학은 잘못되어 작업을 완료할 수 없습니다. |

### 또 보기

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


