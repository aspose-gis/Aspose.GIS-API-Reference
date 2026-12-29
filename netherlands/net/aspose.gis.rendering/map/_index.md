---
title: "Klasse Map"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Map klasse. Map is een verzameling van lagen die via Renderer op elkaar kunnen worden gerenderd."
type: docs
weight: 4170
url: /nl/net/aspose.gis.rendering/map/
---
## Map class

Map is een verzameling van lagen die via [`Renderer`](../renderer/) op elkaar kunnen worden gerenderd.

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Map](map/#constructor)() | Maakt een nieuw exemplaar van de `Map` klasse aan. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Maakt een nieuw exemplaar van de `Map` klasse aan. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Achtergrondkleur van de kaart. Standaard is Transparant. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Haalt het aantal lagen op in de kaart. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Specificeert de grenzen van de kaart om te renderen. Indien ingesteld op `null`, wordt de omvang berekend tijdens het renderen om alle geometrieën in alle lagen op te nemen. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Visuele hoogte van de kaart. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Haalt de laag op op de opgegeven index. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Specificeert opvulling om toe te voegen aan de omvang. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Resolutie die gebruikt wordt om deze kaart te renderen en om te converteren tussen [`Measurement`](../measurement/). Standaard is 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | `[SpatialReferenceSystem](./spatialreferencesystem/) van de kaart.` |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Visuele breedte van de kaart. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Maakt een [`VectorMapLayer`](../vectormaplayer/) aan en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Voegt een laag toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Maakt een [`VectorMapLayer`](../vectormaplayer/) aan en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Maakt een [`VectorMapLayer`](../vectormaplayer/) met standaard symbolizer en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Maakt een [`VectorMapLayer`](../vectormaplayer/) aan en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Maakt een [`RasterMapLayer`](../rastermaplayer/) met standaard colorizer en voegt deze toe aan de kaart. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Maakt een [`VectorMapLayer`](../vectormaplayer/) aan en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Maakt een [`VectorMapLayer`](../vectormaplayer/) aan en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Maakt een [`VectorMapLayer`](../vectormaplayer/) aan en voegt deze toe aan de kaart. Lagen worden gerenderd in toevoegvolgorde. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Vrijgeeft bronnen. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Retourneert een enumerator die door de lagen in de kaart iterereert. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Rendert de kaart naar een bestand. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Rendert de kaart naar een bestand. |

### Zie ook

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


