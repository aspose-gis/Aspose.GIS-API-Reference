---
title: "Klasse LayeredSymbolizer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer klasse. Een symbolizer die verschillende andere symbolizers rendert"
type: docs
weight: 4280
url: /nl/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Een symbolizer die verschillende andere symbolizers rendert.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Maakt een nieuwe instantie. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Maakt een nieuwe instantie. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Haalt het aantal symbolizers op. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Haalt de symbolizer op op de opgegeven index. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Bepaalt de rendervolgorde. ByFeatures - render alle symbolizers voor het object, ga vervolgens verder met het volgende object. ByLayers - render alle objecten met de symbolizer, ga vervolgens verder met de volgende symbolizer. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Voegt de opgegeven symbolizer toe. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Retourneert een enumerator die door de collectie iterereert. |

### Zie ook

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


