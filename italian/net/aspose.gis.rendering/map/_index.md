---
title: "Classe Map"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Rendering.Map. Map è una collezione di livelli che possono essere renderizzati uno sopra l'altro tramite Renderer."
type: docs
weight: 4170
url: /it/net/aspose.gis.rendering/map/
---
## Map class

Map è una collezione di livelli che possono essere renderizzati uno sopra l'altro tramite [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [Map](map/#constructor)() | Crea una nuova istanza della classe `Map`. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Crea una nuova istanza della classe `Map`. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Colore di sfondo della mappa. Predefinito a Trasparente. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Restituisce il numero di livelli nella mappa. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Specifica i limiti della mappa da renderizzare. Se impostato a `null`, l'estensione è calcolata durante il rendering per includere tutte le geometrie in tutti i livelli. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Altezza visiva della mappa. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Restituisce il livello all'indice specificato. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Specifica il padding da aggiungere all'estensione. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Risoluzione da utilizzare per renderizzare questa mappa e per convertire tra [`Measurement`](../measurement/). Predefinita a 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) della mappa. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Larghezza visiva della mappa. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Crea e aggiunge un [`VectorMapLayer`](../vectormaplayer/) alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Aggiunge un layer alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Crea e aggiunge un [`VectorMapLayer`](../vectormaplayer/) alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Crea un [`VectorMapLayer`](../vectormaplayer/) con simbolizzatore predefinito e lo aggiunge alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Crea e aggiunge un [`VectorMapLayer`](../vectormaplayer/) alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Crea un [`RasterMapLayer`](../rastermaplayer/) con colorizzatore predefinito e lo aggiunge alla mappa. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Crea e aggiunge un [`VectorMapLayer`](../vectormaplayer/) alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Crea e aggiunge un [`VectorMapLayer`](../vectormaplayer/) alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Crea e aggiunge un [`VectorMapLayer`](../vectormaplayer/) alla mappa. I layer vengono renderizzati in ordine di aggiunta. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Rilascia le risorse. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Restituisce un enumeratore che itera attraverso i layer nella mappa. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Renderizza la mappa in un file. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Renderizza la mappa in un file. |

### Vedi anche

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


