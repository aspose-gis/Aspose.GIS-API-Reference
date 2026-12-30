---
title: "Clase Map"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Rendering.Map. Map es una colección de capas que pueden renderizarse una sobre otra mediante Renderer."
type: docs
weight: 4170
url: /es/net/aspose.gis.rendering/map/
---
## Map class

Map es una colección de capas que pueden renderizarse una sobre otra mediante [`Renderer`](../renderer/).

```csharp
public class Map : IDisposable, IReadOnlyList<MapLayer>
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Map](map/#constructor)() | Crea una nueva instancia de la clase `Map`. |
| [Map](map/#constructor_1)(Measurement, Measurement) | Crea una nueva instancia de la clase `Map`. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [BackgroundColor](../../aspose.gis.rendering/map/backgroundcolor/) { get; set; } | Color de fondo del mapa. Por defecto es Transparente. |
| [Count](../../aspose.gis.rendering/map/count/) { get; } | Obtiene el número de capas en el mapa. |
| [Extent](../../aspose.gis.rendering/map/extent/) { get; set; } | Especifica los límites del mapa a renderizar. Si se establece en `null`, la extensión se calcula durante el renderizado para incluir todas las geometrías en todas las capas. |
| [Height](../../aspose.gis.rendering/map/height/) { get; set; } | Altura visual del mapa. |
| [Item](../../aspose.gis.rendering/map/item/) { get; } | Obtiene la capa en el índice especificado. |
| [Padding](../../aspose.gis.rendering/map/padding/) { get; set; } | Especifica el relleno a añadir a la extensión. |
| [Resolution](../../aspose.gis.rendering/map/resolution/) { get; set; } | Resolución a usar para renderizar este mapa y convertir entre [`Measurement`](../measurement/). Por defecto es 96. |
| [SpatialReferenceSystem](../../aspose.gis.rendering/map/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](./spatialreferencesystem/) del mapa. |
| [Width](../../aspose.gis.rendering/map/width/) { get; set; } | Ancho visual del mapa. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Add](../../aspose.gis.rendering/map/add/#add)(FeaturesSequence) | Crea y agrega un [`VectorMapLayer`](../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_4)(MapLayer) | Agrega una capa al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_1)(FeaturesSequence, VectorSymbolizer) | Crea y agrega un [`VectorMapLayer`](../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_8)(VectorLayer, bool) | Crea un [`VectorMapLayer`](../vectormaplayer/) con simbolizador predeterminado y lo agrega al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_2)(FeaturesSequence, VectorSymbolizer, Labeling) | Crea y agrega un [`VectorMapLayer`](../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_3)(RasterLayer, RasterColorizer, bool) | Crea un [`RasterMapLayer`](../rastermaplayer/) con colorizador predeterminado y lo agrega al mapa. |
| [Add](../../aspose.gis.rendering/map/add/#add_7)(VectorLayer, VectorSymbolizer, bool) | Crea y agrega un [`VectorMapLayer`](../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_6)(VectorLayer, VectorSymbolizer, Labeling, bool) | Crea y agrega un [`VectorMapLayer`](../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición. |
| [Add](../../aspose.gis.rendering/map/add/#add_5)(VectorLayer, VectorSymbolizer, Labeling, SpatialReferenceSystem, bool) | Crea y agrega un [`VectorMapLayer`](../vectormaplayer/) al mapa. Las capas se renderizan en orden de adición. |
| [Dispose](../../aspose.gis.rendering/map/dispose/)() | Libera recursos. |
| [GetEnumerator](../../aspose.gis.rendering/map/getenumerator/)() | Devuelve un enumerador que itera a través de las capas del mapa. |
| [Render](../../aspose.gis.rendering/map/render/#render)(AbstractPath, Renderer) | Renderiza el mapa en un archivo. |
| [Render](../../aspose.gis.rendering/map/render/#render_1)(string, Renderer) | Renderiza el mapa en un archivo. |

### Ver también

* class [MapLayer](../maplayer/)
* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


