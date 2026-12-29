---
title: "클래스 Rule"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Symbolizers.Rule 클래스. RuleBasedSymbolizer에 대한 사용자 정의 규칙입니다."
type: docs
weight: 4370
url: /ko/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

[`RuleBasedSymbolizer`](../rulebasedsymbolizer/)에 대한 사용자 정의 규칙입니다.

```csharp
public class Rule
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | "filter-rule"가 피처에 심볼라이저를 적용해야 하는지 결정합니다. 반환값이 `true`이면 심볼라이저가 사용되고, 그렇지 않으면 피처가 건너뛰어집니다. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | 이 규칙이 "else-rule"인지 여부를 나타내는 값을 가져옵니다. |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | 이 규칙이 "filter-rule"인지 여부를 나타내는 값을 가져옵니다. |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | 피처에 적용할 심볼라이저. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | 필터 규칙과 일치하지 않을 때마다 피처에 심볼라이저를 적용하는 새 규칙을 생성합니다. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | 필터를 통과할 때마다 피처에 심볼라이저를 적용하는 새 규칙을 생성합니다. |

### 또 보기

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


