---
title: "LayeredSymbolizer Sınıfı"
type: docs
weight: 20
url: /tr/python-net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---

**Summary:** A symbolizer that renders several other symbolizers.

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.LayeredSymbolizer

**Inheritance:** VectorSymbolizer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [LayeredSymbolizer()](#LayeredSymbolizer__1) | Yeni bir örnek oluşturur. |
| [LayeredSymbolizer(rendering_order)](#LayeredSymbolizer_rendering_order_2) | Yeni bir örnek oluşturur. |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| null [static] | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer) | r | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer/) hiçbir şey çizmez ve uygulandığı geometrinin işlenmesini etkili bir şekilde atlar. |
| rendering_order | [RenderingOrder](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder) | r/w | Renderleme sırasını belirler.<br/>            <ul><br/>            <li>[RenderingOrder.BY_FEATURES](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            özelliğin tüm sembolleyicilerini render eder, ardından bir sonraki özelliğe geçer. </li><br/>            <li>[RenderingOrder.BY_LAYERS](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            sembolleyici ile tüm özellikleri render eder, ardından bir sonraki sembolleyiciye geçer. </li><br/>            </ul> |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| [add(symbolizer)](#add_symbolizer_1) | Belirtilen sembolleyiciyi ekler. |


### Constructor: LayeredSymbolizer() {#LayeredSymbolizer__1}


```
 LayeredSymbolizer() 
```

Yeni bir örnek oluşturur.

### Constructor: LayeredSymbolizer(rendering_order) {#LayeredSymbolizer_rendering_order_2}


```
 LayeredSymbolizer(rendering_order) 
```

Yeni bir örnek oluşturur.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| rendering_order | [RenderingOrder](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder) | Renderleme sırasını belirler.<br/>            <ul><br/>            <li>[RenderingOrder.BY_FEATURES](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            tüm sembolleyicilerle özelliği render eder, ardından bir sonraki özelliğe geçer. </li><br/>            <li>[RenderingOrder.BY_LAYERS](/psd/python-net/aspose.gis.rendering.symbolizers/renderingorder/) -<br/>            bir sembolleyici ile tüm özellikleri render eder, ardından bir sonraki sembolleyiciye geçmek için özellikleri çizmeye devam eder. </li><br/>            </ul> |

### Method: add(symbolizer) {#add_symbolizer_1}


```
 add(symbolizer) 
```

Belirtilen sembolleyiciyi ekler.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| symbolizer | [VectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/vectorsymbolizer) | Eklenecek sembolleyici. |

