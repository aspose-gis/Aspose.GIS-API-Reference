---
title: "Classe LayeredSymbolizer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer. Un simbolizzatore che rende diversi altri simbolizzatori"
type: docs
weight: 4280
url: /it/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Un symbolizer che rende diversi altri symbolizer.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Crea una nuova istanza. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Crea una nuova istanza. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Ottiene il numero di simbolizzatori. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Ottiene il simbolizzatore all'indice specificato. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Determina l'ordine di rendering. ByFeatures - renderizza tutti i simbolizzatori per la feature, poi passa alla feature successiva. ByLayers - renderizza tutte le feature con il simbolizzatore, poi passa al simbolizzatore successivo. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Aggiunge il simbolizzatore specificato. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Restituisce un enumeratore che itera attraverso la collezione. |

### Vedi anche

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


