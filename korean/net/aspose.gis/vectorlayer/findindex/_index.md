---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "VectorLayer 메서드. 조건에 따라 Feature 인덱스를 검색합니다."
type: docs
weight: 140
url: /ko/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

조건에 따라 [`Feature`](../../feature/) 인덱스를 검색합니다.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 매치 | Func`2 | 검색을 위한 술어. |

### 반환 값

조건을 만족하는 첫 번째 [`Feature`](../../feature/)의 0부터 시작하는 인덱스이며, *match*에 의해 정의된 조건을 만족하는 경우; 찾지 못하면 -1을 반환합니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | predicate가 null인 경우. |

### 또 보기

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


