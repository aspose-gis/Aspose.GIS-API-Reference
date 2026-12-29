---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Geometry 메서드. WellKnown Binary 표현에서 지오메트리를 생성합니다."
type: docs
weight: 470
url: /ko/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Well-Known Binary 표현을 사용하여 기하학을 생성합니다.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| wkb | Byte[] | 지오메트리의 Well-Known Binary 표현. |

### 반환 값

인수에 의해 표현된 기하학.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null입니다. |
| NotSupportedException | 인수가 지원되지 않는 유형의 기하학을 나타냅니다. |
| FormatException | 인수가 유효한 Well-Known Binary가 아닙니다. |

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Well-Known Binary 표현을 사용하여 기하학을 생성합니다.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| wkb | Byte[] | 지오메트리의 Well-Known Binary 표현. |
| spatialReferenceSystem | SpatialReferenceSystem | 기하학에 할당될 공간 참조 시스템. |

### 반환 값

인수에 의해 표현된 기하학.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 null입니다. |
| NotSupportedException | 인수가 지원되지 않는 유형의 기하학을 나타냅니다. |
| FormatException | 인수가 유효한 Well-Known Binary가 아닙니다. |

## 비고

지오메트리 뒤에 추가 바이트가 있으면 FormatException 예외가 발생합니다.

### 또 보기

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


