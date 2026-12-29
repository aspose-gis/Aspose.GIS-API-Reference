---
title: "IGeometry.AsText"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "IGeometry 메서드. 이 기하학을 WellKnown Text 표현으로 변환합니다"
type: docs
weight: 120
url: /ko/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

이 지오메트리를 Well-Known Text 표현으로 변환합니다.

```csharp
public string AsText()
```

### 반환 값

이 지오메트리의 Well-Known Text 표현입니다.

## 비고

이 메서드의 출력은 Iso WKT 변형 형식입니다.

### 또 보기

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

이 지오메트리를 Well-Known Text 표현으로 변환합니다.

```csharp
public string AsText(WktVariant variant)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| variant | WktVariant | 사용할 Well-Known Text 변형입니다. |

### 반환 값

이 지오메트리의 Well-Known Text 표현입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| NotSupportedException | 요청한 WKT 변형에서는 이 기하학을 지원하지 않습니다. 다음 기하학은 Iso WKT 변형에서만 지원됩니다: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) 다른 모든 기하학은 모든 WKT 변형에서 지원됩니다. |
| ArgumentOutOfRangeException | *variant* 은(는) 유효한 [`WktVariant`](../../wktvariant/)이 아닙니다. |

### 또 보기

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

이 지오메트리를 Well-Known Text 표현으로 변환합니다.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| variant | WktVariant | 사용할 Well-Known Text 변형입니다. |
| format | NumericFormat | 문자열 변환을 위한 좌표 형식입니다. 자세한 내용은 [`NumericFormat`](../../../aspose.gis/numericformat/)을 참조하십시오. |

### 반환 값

이 지오메트리의 Well-Known Text 표현입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| NotSupportedException | Geometry를 요청된 WKT 변형으로 표현할 수 없습니다. 현재 이는 Geometry의 [`HasCurveGeometry`](../hascurvegeometry/)가 `true`이고 WKT 변형이 SimpleFeatureAccessOutdated인 경우에 발생합니다. |
| ArgumentOutOfRangeException | *variant* 은(는) 유효한 [`WktVariant`](../../wktvariant/)이 아닙니다. |

### 또 보기

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


