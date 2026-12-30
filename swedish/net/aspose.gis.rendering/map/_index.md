---
title: "Klass Map"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Map-klass. Map är en samling lager som kan renderas ovanpå varandra via Renderer"
type: docs
weight: 4170
url: /sv/net/aspose.gis.rendering/map/
---
## Map class

Map är en samling lager som kan renderas ovanpå varandra via [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Map](map/#constructor)() | Skapar en ny instans av `Map`-klassen. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Skapar en ny instans av `Map`-klassen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Bakgrundsfärg för kartan. Standard är Transparent. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Hämtar antalet lager i kartan. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Anger gränserna för kartan som ska renderas. Om den är satt till `null` beräknas omfattningen under rendering för att inkludera alla geometrier i alla lager. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Visuell höjd på kartan. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Hämtar lagret på det angivna indexet. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Anger utfyllnad att lägga till i omfattningen. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Upplösning som ska användas för att rendera denna karta och för att konvertera mellan [`Measurement`](../measurement/). Standard är 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | `[SpatialReferenceSystem](./spatialreferencesystem/) för kartan.` |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Visuell bredd på kartan. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Skapar och lägger till ett [`VectorMapLayer`](../vectormaplayer/) till kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Lägger till ett lager i kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Skapar och lägger till ett [`VectorMapLayer`](../vectormaplayer/) till kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Skapar ett [`VectorMapLayer`](../vectormaplayer/) med standard‑symbolisator och lägger till det i kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Skapar och lägger till ett [`VectorMapLayer`](../vectormaplayer/) till kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Skapar ett [`RasterMapLayer`](../rastermaplayer/) med standard‑färgsättare och lägger till det i kartan. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Skapar och lägger till ett [`VectorMapLayer`](../vectormaplayer/) till kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Skapar och lägger till ett [`VectorMapLayer`](../vectormaplayer/) till kartan. Lager renderas i tilläggsordning. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Skapar och lägger till ett [`VectorMapLayer`](../vectormaplayer/) till kartan. Lager renderas i tilläggsordning. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Frigör resurser. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Returnerar en enumerator som itererar genom lagren i kartan. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Renderar kartan till en fil. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Renderar kartan till en fil. |

### Se även

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


