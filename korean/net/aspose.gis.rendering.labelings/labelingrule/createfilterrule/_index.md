---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "LabelingRule 메서드. 필터를 통과할 때 피처에 라벨링을 적용하는 새 규칙을 생성합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

필터를 통과할 때마다 피처에 라벨링을 적용하는 새 규칙을 생성합니다.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 필터 | Func`2 | 라벨링을 언제 사용해야 하는지 결정합니다. |
| 라벨링 | 라벨링 | 적용할 라벨링. |

### 반환 값

새 LabelingRule 객체.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 필터는 `null`입니다. |

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


