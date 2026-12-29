---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RuleBasedLabeling 메서드. 새 LabelingRule을 추가합니다."
type: docs
weight: 40
url: /ko/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

새 [`LabelingRule`](../../labelingrule/)을 추가합니다.

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 필터 | Func`2 | 라벨링을 언제 피처에 적용할지 결정합니다. |
| 라벨링 | 라벨링 | *filter*가 true를 반환할 때 피처에 적용할 라벨링. |

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

규칙을 추가합니다.

```csharp
public void Add(LabelingRule rule)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 규칙 | LabelingRule | 추가할 규칙. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


