---
title: "클래스 LayeredSymbolizer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer 클래스. 여러 다른 심볼라이저를 렌더링하는 심볼라이저입니다"
type: docs
weight: 4280
url: /ko/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

여러 다른 심볼라이저를 렌더링하는 심볼라이저입니다.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | 새 인스턴스를 생성합니다. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | 새 인스턴스를 생성합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | 심볼라이저의 수를 가져옵니다. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | 지정된 인덱스에 있는 심볼라이저를 가져옵니다. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | 렌더링 순서를 결정합니다. ByFeatures - 해당 피처에 대한 모든 심볼라이저를 렌더링한 후 다음 피처로 진행합니다. ByLayers - 심볼라이저를 사용해 모든 피처를 렌더링한 후 다음 심볼라이저로 진행합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | 지정된 심볼라이저를 추가합니다. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | 컬렉션을 순회하는 열거자를 반환합니다. |

### 또 보기

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


