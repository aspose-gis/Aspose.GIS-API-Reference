---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "FeaturesSequence 메서드. LINQ를 사용하여 선택 기준을 단일 쿼리로 결합합니다"
type: docs
weight: 110
url: /ko/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

linq를 사용하여 선택 기준을 하나의 쿼리로 결합합니다.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| filteringPredicate | Func`2 | 필터링을 위한 람다 함수. |

### 반환 값

선택 조건을 만족하는 속성 값을 가진 피처들.

### 예외

| 예외 | 조건 |
| --- | --- |
| NullReferenceException | 기본 시퀀스가 null이거나 프레디케이트가 null인 경우. |

### 또 보기

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


