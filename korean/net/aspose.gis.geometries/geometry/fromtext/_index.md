---
title: "Geometry.FromText"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. WellKnown Text 표현에서 기하학을 생성합니다."
type: docs
weight: 480
url: /ko/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Well-Known Text 표현을 사용하여 기하학을 생성합니다.

```csharp
public static IGeometry FromText(string wkt)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| wkt | String | 기하학의 Well-Known Text 표현. |

### 반환 값

인수에 의해 표현된 기하학.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null입니다. |
| NotSupportedException | 인수가 지원되지 않는 유형의 기하학을 나타냅니다. |
| FormatException | 인수가 올바른 Well-Known Text가 아닙니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Well-Known Text 표현을 사용하여 기하학을 생성합니다.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| wkt | String | 기하학의 Well-Known Text 표현. |
| spatialReferenceSystem | SpatialReferenceSystem | 기하학에 할당될 공간 참조 시스템. |

### 반환 값

인수에 의해 표현된 기하학.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null입니다. |
| NotSupportedException | 인수가 지원되지 않는 유형의 기하학을 나타냅니다. |
| FormatException | 인수가 올바른 Well-Known Text가 아닙니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


