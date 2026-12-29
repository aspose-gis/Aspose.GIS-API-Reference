---
title: "Extent.Grow"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Extent 메서드. 이 범위를 확장하여 인수를 포함하도록 합니다."
type: docs
weight: 160
url: /ko/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

이 범위를 확장하여 인수를 포함하도록 합니다.

```csharp
public void Grow(Extent extent)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| extent | Extent | 다른 범위. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) 이 Extent와 인수가 모두 `null`이 아니며 서로 같지 않습니다. |

## 비고

이 SRS의 [`SpatialReferenceSystem`](../spatialreferencesystem/)이 `null`이면 인수의 SRS로 업데이트됩니다.

### 또 보기

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

이 범위를 확장하여 지정된 점을 포함하도록 합니다.

```csharp
public void Grow(double x, double y)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 포함할 X 좌표. |
| y | Double | 포함할 Y 좌표. |

### 또 보기

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


