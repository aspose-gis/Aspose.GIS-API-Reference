---
title: "IGeometry.AsBinary"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IGeometry 메서드. 이 지오메트리를 WellKnown Binary 표현으로 변환합니다."
type: docs
weight: 100
url: /ko/net/aspose.gis.geometries/igeometry/asbinary/
---
## AsBinary() {#asbinary}

이 지오메트리를 Well-Known Binary 표현으로 변환합니다.

```csharp
public byte[] AsBinary()
```

### 반환 값

이 지오메트리의 Well-Known Binary 표현.

## 비고

이 메서드의 출력은 Iso WKB 변형 형식입니다.

### 또 보기

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

이 지오메트리를 Well-Known Binary 표현으로 변환합니다.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| variant | WkbVariant | 사용할 Well-Known Binary 변형. |

### 반환 값

이 지오메트리의 Well-Known Binary 표현.

### 예외

| 예외 | 조건 |
| --- | --- |
| NotSupportedException | Geometry를 요청된 WKB 변형으로 표현할 수 없습니다. 현재 이는 지오메트리의 [`HasCurveGeometry`](../hascurvegeometry/)가 `true`이고 WKB 변형이 SimpleFeatureAccessOutdated인 경우에 발생합니다. |
| ArgumentOutOfRangeException | *variant* 은 유효한 [`WkbVariant`](../../wkbvariant/)이 아닙니다. |

### 또 보기

* enum [WkbVariant](../../wkbvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


