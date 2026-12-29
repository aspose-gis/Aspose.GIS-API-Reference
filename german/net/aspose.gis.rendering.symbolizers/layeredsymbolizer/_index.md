---
title: "Klasse LayeredSymbolizer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer Klasse. Ein Symbolisierer, der mehrere andere Symbolisierer rendert"
type: docs
weight: 4280
url: /de/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Ein Symbolizer, der mehrere andere Symbolizer rendert.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Erstellt eine neue Instanz. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Erstellt eine neue Instanz. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Ermittelt die Anzahl der Symbolisierer. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Ermittelt den Symbolisierer am angegebenen Index. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Bestimmt die Renderreihenfolge. ByFeatures – rendert alle Symbolisierer für das Feature und fährt dann mit dem nächsten Feature fort. ByLayers – rendert alle Features mit dem Symbolisierer und fährt dann mit dem nächsten Symbolisierer fort. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Fügt den angegebenen Symbolisierer hinzu. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Gibt einen Enumerator zurück, der die Sammlung durchläuft. |

### Siehe auch

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


