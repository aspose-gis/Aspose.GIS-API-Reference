---
title: "Klass LayeredSymbolizer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer-klass. En symboliserare som renderar flera andra symboliserare"
type: docs
weight: 4280
url: /sv/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

En symbolizer som renderar flera andra symbolizers.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Skapar ny instans. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Skapar ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Hämtar antalet symboliserare. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Hämtar symboliseraren vid det angivna indexet. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Bestämmer renderingsordningen. ByFeatures – rendera alla symboliserare för funktionen, fortsätt sedan till nästa funktion. ByLayers – rendera alla funktioner med symboliseraren, fortsätt sedan till nästa symboliserare. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Lägger till den angivna symboliseraren. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Returnerar en enumerator som itererar genom samlingen. |

### Se även

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


