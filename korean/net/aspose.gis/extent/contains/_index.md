---
title: "Extent.Contains"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Extent 메서드. 이 범위가 인수로 정의된 좌표를 포함하는지 판단합니다."
type: docs
weight: 120
url: /ko/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

이 범위가 인수로 정의된 좌표를 포함하는지 여부를 결정합니다.

```csharp
public bool Contains(double x, double y)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 좌표의 X. |
| y | Double | 좌표의 Y. |

### 반환 값

좌표가 경계 상자 내부에 있는지 여부를 나타내는 값.

## 비고

이 [`Extent`](../)의 경계에 위치한 좌표는 이 [`Extent`](../)에 포함된 것으로 간주됩니다.

### 또 보기

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

이 범위가 인수를 포함하는지 여부를 결정합니다.

```csharp
public bool Contains(Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| extent | Extent | 다른 Extent. |

### 반환 값

이 범위가 인수를 포함하는지 여부를 나타내는 값.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 이 Extent와 인수가 모두 `null`이 아니며 서로 같지 않습니다. |

## 비고

이 [`Extent`](../)의 경계에 위치한 좌표는 이 [`Extent`](../)에 포함된 것으로 간주됩니다. 이 때문에, 동일한 범위는 서로를 포함하는 것으로 간주됩니다.

### 또 보기

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

이 범위가 인수를 포함하는지 여부를 결정합니다.

```csharp
public bool Contains(IGeometry geometry)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 지오메트리 | IGeometry | 포함 여부를 테스트하기 위한 기하학. |

### 반환 값

이 범위가 인수를 포함하는지 여부를 나타내는 값.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 이 Extent와 인수가 모두 `null`이 아니며 서로 같지 않습니다. |

## 비고

이 [`Extent`](../)의 경계에 위치한 좌표는 이 [`Extent`](../)에 포함된 것으로 간주됩니다.

### 또 보기

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


