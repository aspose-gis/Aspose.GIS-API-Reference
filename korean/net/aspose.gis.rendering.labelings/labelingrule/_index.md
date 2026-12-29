---
title: "클래스 LabelingRule"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule 클래스. RuleBasedLabeling에 대한 사용자 정의 규칙입니다."
type: docs
weight: 4080
url: /ko/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

[`RuleBasedLabeling`](../rulebasedlabeling/)에 대한 사용자 정의 규칙입니다.

```csharp
public class LabelingRule
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | "filter-rule"이 피처에 라벨링을 적용해야 하는지 결정합니다. `true`를 반환하면 라벨링이 사용되고, 그렇지 않으면 피처가 건너뛰어집니다. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | 이 규칙이 "else-rule"인지 여부를 나타내는 값을 가져옵니다. |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | 이 규칙이 "filter-rule"인지 여부를 나타내는 값을 가져옵니다. |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | 피처에 적용할 라벨링. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | 필터 규칙과 일치하지 않을 때마다 피처에 라벨링을 적용하는 새 규칙을 생성합니다. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | 필터를 통과할 때마다 피처에 라벨링을 적용하는 새 규칙을 생성합니다. |

### 또 보기

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


