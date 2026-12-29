---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Rule 메서드. 필터를 통과할 때마다 피처에 심볼라이저를 적용하는 새 규칙을 생성합니다."
type: docs
weight: 20
url: /ko/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

필터를 통과할 때마다 피처에 심볼라이저를 적용하는 새 규칙을 생성합니다.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 필터 | Func`2 | 심볼라이저를 언제 사용해야 하는지 결정합니다. |
| 심볼라이저 | VectorSymbolizer | 적용할 심볼라이저. |

### 반환 값

새 Rule 객체.

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 필터는 `null`입니다. |

### 또 보기

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


