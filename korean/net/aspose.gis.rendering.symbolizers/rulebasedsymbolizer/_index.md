---
title: "클래스 RuleBasedSymbolizer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer 클래스. 사용자 정의 규칙에 따라 피처 기하학에 심볼라이저를 적용합니다"
type: docs
weight: 4380
url: /ko/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

사용자 정의 규칙에 따라 피처 기하학에 심볼라이저를 적용합니다.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | 기본 생성자. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | 규칙의 수를 가져옵니다. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | 지정된 인덱스에 있는 규칙을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | 규칙을 추가합니다. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | 새 [`Rule`](../rule/)을 추가합니다. |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | 필터링 규칙과 일치하지 않는 피처에 적용될 심볼라이저를 추가합니다. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | 규칙을 반복하는 열거자를 반환합니다. |

### 또 보기

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


