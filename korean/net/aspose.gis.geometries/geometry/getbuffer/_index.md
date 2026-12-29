---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. 이 지오메트리 주변에 버퍼 영역을 계산합니다"
type: docs
weight: 210
url: /ko/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

이 지오메트리 주변에 버퍼 영역을 계산합니다.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 거리 | Double | 버퍼 영역의 너비. |
| quadrantSegments | Int32 | 곡률 90도를 근사하는 데 사용되는 세그먼트 수입니다. 이 값이 클수록 곡선을 더 정확히 근사합니다. 기본값은 30입니다. |

### 반환 값

이 지오메트리로부터 지정된 거리 이내에 있는 모든 점을 나타내는 지오메트리입니다. 결과 유형은 [`Null`](../null/), [`IPolygon`](../../ipolygon/) 또는 [`IMultiPolygon`](../../imultipolygon/) 중 하나입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| InvalidOperationException | 이 지오메트리는 유효하지 않아 작업을 완료할 수 없습니다. |
| ArgumentOutOfRangeException | Quadrant segments가 0 이하입니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


