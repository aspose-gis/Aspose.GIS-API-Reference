---
title: "LayeredSymbolizer-klasse"
type: docs
weight: 20
url: /nl/python-net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---

**Summary:** A symbolizer that renders several other symbolizers.

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.LayeredSymbolizer

**Inheritance:** VectorSymbolizer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Beschrijving** |
| :- | :- |
| [LayeredSymbolizer()](#LayeredSymbolizer__1) | Maakt een nieuwe instantie aan. |
| [LayeredSymbolizer(rendering_order)](#LayeredSymbolizer_rendering_order_2) | Maakt een nieuwe instantie aan. |
## **Properties**
| **Name** | **Type** | **Access** | **Beschrijving** |
| :- | :- | :- | :- |
| null [static] | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer) | r | De [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer/) tekent niets en slaat effectief het renderen van een geometrie waarop het wordt toegepast over. |
| rendering_order | [RenderingOrder](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder) | r/w | Bepaalt de rendervolgorde.<br/>            <ul><br/>            <li>[RenderingOrder.BY_FEATURES](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            render alle symbolizers voor de feature, vervolgens doorgaan naar de volgende feature. </li><br/>            <li>[RenderingOrder.BY_LAYERS](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            render alle features met de symbolizer, vervolgens doorgaan naar de volgende symbolizer. </li><br/>            </ul> |
## **Methods**
| **Name** | **Beschrijving** |
| :- | :- |
| [add(symbolizer)](#add_symbolizer_1) | Voegt de opgegeven symbolizer toe. |


### Constructor: LayeredSymbolizer() {#LayeredSymbolizer__1}


```
 LayeredSymbolizer() 
```

Maakt een nieuwe instantie aan.

### Constructor: LayeredSymbolizer(rendering_order) {#LayeredSymbolizer_rendering_order_2}


```
 LayeredSymbolizer(rendering_order) 
```

Maakt een nieuwe instantie aan.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| rendering_order | [RenderingOrder](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder) | Bepaalt de rendervolgorde.<br/>            <ul><br/>            <li>[RenderingOrder.BY_FEATURES](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            render feature met alle symbolizers, vervolgens doorgaan naar de volgende feature. </li><br/>            <li>[RenderingOrder.BY_LAYERS](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            render alle features met een symbolizer, vervolgens doorgaan met het tekenen van features naar de volgende symbolizer. </li><br/>            </ul> |

### Method: add(symbolizer) {#add_symbolizer_1}


```
 add(symbolizer) 
```

Voegt de opgegeven symbolizer toe.

**Parameters:**

| Parameter | Type | Beschrijving |
| :- | :- | :- |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer) | De toe te voegen symbolizer. |

