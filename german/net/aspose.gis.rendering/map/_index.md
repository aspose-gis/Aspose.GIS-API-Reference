---
title: "Klasse Map"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.Map Klasse. Map ist eine Sammlung von Ebenen, die übereinander über Renderer gerendert werden können"
type: docs
weight: 4170
url: /de/net/aspose.gis.rendering/map/
---
## Map class

Map ist eine Sammlung von Ebenen, die übereinander über [`Renderer`](../renderer/) gerendert werden können.

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Map](map/#constructor)() | Erstellt eine neue Instanz der `Map`‑Klasse. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Erstellt eine neue Instanz der `Map`‑Klasse. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Hintergrundfarbe der Karte. Standardmäßig Transparent. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Gibt die Anzahl der Ebenen in der Karte zurück. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Gibt die Grenzen der zu rendernden Karte an. Wenn auf `null` gesetzt, wird der Umfang während des Renderns berechnet, um alle Geometrien in allen Ebenen einzuschließen. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Visuelle Höhe der Karte. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Gibt die Ebene am angegebenen Index zurück. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Gibt den Abstand an, der zur Ausdehnung hinzugefügt werden soll. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Auflösung, die zum Rendern dieser Karte und zum Konvertieren zwischen [`Measurement`](../measurement/) verwendet wird. Standardwert ist 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) der Karte. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Visuelle Breite der Karte. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Erstellt und fügt ein [`VectorMapLayer`](../vectormaplayer/) zur Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Fügt der Karte eine Ebene hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Erstellt und fügt ein [`VectorMapLayer`](../vectormaplayer/) zur Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Erstellt ein [`VectorMapLayer`](../vectormaplayer/) mit Standard-Symbolisierer und fügt es der Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Erstellt und fügt ein [`VectorMapLayer`](../vectormaplayer/) zur Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Erstellt ein [`RasterMapLayer`](../rastermaplayer/) mit Standard-Farbzuweiser und fügt es der Karte hinzu. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Erstellt und fügt ein [`VectorMapLayer`](../vectormaplayer/) zur Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Erstellt und fügt ein [`VectorMapLayer`](../vectormaplayer/) zur Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Erstellt und fügt ein [`VectorMapLayer`](../vectormaplayer/) zur Karte hinzu. Ebenen werden in der Hinzufügungsreihenfolge gerendert. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Gibt Ressourcen frei. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Gibt einen Enumerator zurück, der die Ebenen in der Karte durchläuft. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Rendert die Karte in eine Datei. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Rendert die Karte in eine Datei. |

### Siehe auch

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


