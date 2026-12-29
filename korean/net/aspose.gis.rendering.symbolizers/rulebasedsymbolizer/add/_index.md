---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RuleBasedSymbolizer 메서드. 새 Rule을 추가합니다"
type: docs
weight: 40
url: /ko/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

새 [`Rule`](../../rule/)을 추가합니다.

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 필터 | Func`2 | 심볼라이저를 피처에 적용할 시점을 결정합니다. |
| 심볼라이저 | VectorSymbolizer | *filter*가 true를 반환할 때 피처에 적용할 심볼라이저. |

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

규칙을 추가합니다.

```csharp
public void Add(Rule rule)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 규칙 | Rule | 추가할 규칙. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 인수가 `null`입니다. |

### 또 보기

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


