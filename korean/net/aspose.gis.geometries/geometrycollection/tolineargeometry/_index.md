---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "GeometryCollection 메서드. 기본 허용오차를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다"
type: docs
weight: 220
url: /ko/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

기본 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### 반환 값

곡선 지오메트리가 없는 지오메트리입니다. 이는 기본 `tolerance`를 사용한 [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/)와 동등합니다. 기본 `tolerance` 값은 이 지오메트리의 [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)에 따라 달라집니다:  투영된 SRS의 경우 허용오차는 0.001 미터(SRS 단위)  지리적 SRS의 경우 허용오차는 `1e-5`도(SRS 단위)  알 수 없는 SRS의 경우 허용오차는 `1e-5`  적용된 변환에 대한 자세한 내용은 [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) 사양을 참조하십시오.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 이 기하학은 잘못되어 작업을 완료할 수 없습니다. |

### 또 보기

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

지정된 `tolerance`를 사용하여 이 지오메트리의 근사 또는 동등한 비곡선 버전을 가져옵니다.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 허용오차 | Double | 사용할 `tolerance`. 결과는 곡선 지오메트리와의 거리가 `tolerance`보다 작도록 보장됩니다. |

### 반환 값

곡선 지오메트리가 없는 지오메트리입니다. 다음 변환이 적용됩니다: CircularStrings는 지정된 *tolerance*와 함께 선형화되어 LineString으로 변환됩니다. CompoundCurves는 `LineString`으로 결합됩니다. CurvePolygons는 Polygon으로 변환됩니다. MultiCurves는 MultiCurves로 변환됩니다. MultiSurfaces는 MultiPolygon으로 변환됩니다. 결과적으로 출력 지오메트리의 [`HasCurveGeometry`](../../igeometry/hascurvegeometry/)는 `false`입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance`이 `0` 이하입니다. |
| InvalidOperationException | 이 기하학은 잘못되어 작업을 완료할 수 없습니다. |

### 또 보기

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


