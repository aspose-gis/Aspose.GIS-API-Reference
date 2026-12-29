---
title: "클래스 RuleBasedLabeling"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Labelings.RuleBasedLabeling 클래스. 사용자 정의 규칙에 따라 피처에 라벨링을 적용합니다."
type: docs
weight: 4140
url: /ko/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

사용자 정의 규칙에 따라 피처에 라벨링을 적용합니다.

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | 기본 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | 규칙의 수를 가져옵니다. |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | 지정된 인덱스에 있는 규칙을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | 규칙을 추가합니다. |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | 새 [`LabelingRule`](../labelingrule/)을 추가합니다. |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | 필터링 규칙과 일치하지 않는 피처에 적용될 라벨링을 추가합니다. |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | 규칙을 반복하는 열거자를 반환합니다. |

### 또 보기

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


