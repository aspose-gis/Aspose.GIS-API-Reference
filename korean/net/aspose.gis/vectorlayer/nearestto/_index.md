---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. 제공된 좌표에 가장 가까운 피처를 가져옵니다."
type: docs
weight: 170
url: /ko/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

제공된 좌표에 가장 가까운 피처를 가져옵니다.

```csharp
public Feature NearestTo(double x, double y)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 좌표의 X. |
| y | Double | 좌표의 Y. |

### 반환 값

제공된 좌표에 가장 가까운 피처.

### 또 보기

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

제공된 점에 가장 가까운 피처를 가져옵니다.

```csharp
public Feature NearestTo(IPoint point)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 점 | IPoint | 점. |

### 반환 값

제공된 점에 가장 가까운 피처.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | Point가 `null`입니다. |
| ArgumentException | Point가 비어 있거나 유효하지 않습니다. |

### 또 보기

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


