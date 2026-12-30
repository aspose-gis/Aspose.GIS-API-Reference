---
title: "LayeredSymbolizer 클래스"
type: docs
weight: 20
url: /ko/python-net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---

**Summary:** A symbolizer that renders several other symbolizers.

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.LayeredSymbolizer

**Inheritance:** VectorSymbolizer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **설명** |
| :- | :- |
| [LayeredSymbolizer()](#LayeredSymbolizer__1) | 새 인스턴스를 생성합니다. |
| [LayeredSymbolizer(rendering_order)](#LayeredSymbolizer_rendering_order_2) | 새 인스턴스를 생성합니다. |
## **Properties**
| **Name** | **Type** | **Access** | **설명** |
| :- | :- | :- | :- |
| null [static] | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer) | r | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer/)은 아무 것도 그리지 않으며 적용된 지오메트리의 렌더링을 효과적으로 건너뜁니다. |
| rendering_order | [RenderingOrder](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder) | r/w | 렌더링 순서를 결정합니다.<br/>            <ul><br/>            <li>[RenderingOrder.BY_FEATURES](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            특성에 대한 모든 심볼라이저를 렌더링한 다음 다음 특성으로 진행합니다. </li><br/>            <li>[RenderingOrder.BY_LAYERS](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            심볼라이저를 사용하여 모든 특성을 렌더링한 다음 다음 심볼라이저로 진행합니다. </li><br/>            </ul> |
## **Methods**
| **Name** | **설명** |
| :- | :- |
| [add(symbolizer)](#add_symbolizer_1) | 지정된 심볼라이저를 추가합니다. |


### Constructor: LayeredSymbolizer() {#LayeredSymbolizer__1}


```
 LayeredSymbolizer() 
```

새 인스턴스를 생성합니다.

### Constructor: LayeredSymbolizer(rendering_order) {#LayeredSymbolizer_rendering_order_2}


```
 LayeredSymbolizer(rendering_order) 
```

새 인스턴스를 생성합니다.

**Parameters:**

| 매개변수 | 형식 | 설명 |
| :- | :- | :- |
| rendering_order | [RenderingOrder](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder) | 렌더링 순서를 결정합니다.<br/>            <ul><br/>            <li>[RenderingOrder.BY_FEATURES](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            모든 심볼라이저로 특성을 렌더링한 다음 다음 특성으로 진행합니다. </li><br/>            <li>[RenderingOrder.BY_LAYERS](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            심볼라이저 하나로 모든 특성을 렌더링한 다음 다음 심볼라이저로 특성 그리기를 진행합니다. </li><br/>            </ul> |

### Method: add(symbolizer) {#add_symbolizer_1}


```
 add(symbolizer) 
```

지정된 심볼라이저를 추가합니다.

**Parameters:**

| 매개변수 | 형식 | 설명 |
| :- | :- | :- |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer) | 추가할 심볼라이저. |

