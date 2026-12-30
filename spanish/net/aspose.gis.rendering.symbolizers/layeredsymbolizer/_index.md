---
title: "Clase LayeredSymbolizer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Rendering.Symbolizers.LayeredSymbolizer. Un simbolizador que renderiza varios otros simbolizadores"
type: docs
weight: 4280
url: /es/net/aspose.gis.rendering.symbolizers/layeredsymbolizer/
---
## LayeredSymbolizer class

Un simbolizador que renderiza varios otros simbolizadores.

```csharp
public class LayeredSymbolizer : VectorSymbolizer, IReadOnlyList<VectorSymbolizer>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [LayeredSymbolizer](layeredsymbolizer/#constructor)() | Crea una nueva instancia. |
| [LayeredSymbolizer](layeredsymbolizer/#constructor_1)(RenderingOrder) | Crea una nueva instancia. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/count/) { get; } | Obtiene el número de simbolizadores. |
| [Item](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/item/) { get; } | Obtiene el simbolizador en el índice especificado. |
| [RenderingOrder](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/renderingorder/) { get; set; } | Determina el orden de renderizado. ByFeatures - renderiza todos los simbolizadores para la entidad, luego procede a la siguiente entidad. ByLayers - renderiza todas las entidades con el simbolizador, luego procede al siguiente simbolizador. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/add/)(VectorSymbolizer) | Agrega el simbolizador especificado. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/layeredsymbolizer/getenumerator/)() | Devuelve un enumerador que itera a través de la colección. |

### Ver también

* class [VectorSymbolizer](../vectorsymbolizer/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


