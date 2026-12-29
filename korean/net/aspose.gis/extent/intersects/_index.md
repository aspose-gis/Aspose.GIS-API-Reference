---
title: "Extent.Intersects"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Extent 메서드. 이 Extent가 인수와 교차하는지 여부를 결정합니다"
type: docs
weight: 190
url: /ko/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

이 범위가 인수와 교차하는지 여부를 결정합니다.

```csharp
public bool Intersects(Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| extent | Extent | 다른 Extent. |

### 반환 값

값, 이 Extent가 인수와 교차하는지 여부를 나타냅니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 이 Extent와 인수가 모두 `null`이 아니며 서로 같지 않습니다. |

### 또 보기

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

이 범위가 인수와 교차하는지 여부를 결정합니다.

```csharp
public bool Intersects(IGeometry geometry)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 지오메트리 | IGeometry | 교차를 테스트할 기하학 |

### 반환 값

값, 이 Extent가 인수와 교차하는지 여부를 나타냅니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 이 Extent와 인수가 모두 `null`이 아니며 서로 같지 않습니다. |

### 또 보기

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


