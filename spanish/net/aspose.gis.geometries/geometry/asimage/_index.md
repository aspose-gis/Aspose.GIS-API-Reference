---
title: "Geometry.AsImage"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Exporta esta geometría a una representación de imagen"
type: docs
weight: 120
url: /es/net/aspose.gis.geometries/geometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

Exporta esta geometría a una representación de imagen.

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| outputPath | AbstractPath | Ruta al archivo de imagen de salida. |
| width | Medida | Ancho del mapa. |
| height | Medida | Altura del mapa. |
| renderer | Renderizador | Renderizador a usar. |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Cualquier argumento `null`. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../../aspose.gis/gisexception/) | Un error al procesar o leer datos GIS. |
| ArgumentException | La unidad del ancho o la altura es !:Unit.MapUnits. |
| ArgumentOutOfRangeException | El ancho o la altura es negativo o cero. |

### Ver también

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

Exporta esta geometría a una representación de imagen.

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| outputPath | String | Ruta al archivo de imagen de salida. |
| width | Medida | Ancho del mapa. |
| height | Medida | Altura del mapa. |
| renderer | Renderizador | Renderizador a usar. |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Cualquier argumento `null`. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../../aspose.gis/gisexception/) | Un error al procesar o leer datos GIS. |
| ArgumentException | La unidad del ancho o la altura es !:Unit.MapUnits. |
| ArgumentOutOfRangeException | El ancho o la altura es negativo o cero. |

### Ver también

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

Exporta esta geometría a una representación de imagen.

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| width | Medida | Ancho del mapa. |
| height | Medida | Altura del mapa. |
| renderer | Renderizador | Renderizador a usar. |
| symbolizer | VectorSymbolizer | Un symbolizer para usar en el renderizado. Si `null`, se utiliza el symbolizer predeterminado. |

### Valor devuelto

La imagen como flujo

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Cualquier argumento `null`. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../../aspose.gis/gisexception/) | Un error al procesar o leer datos GIS. |
| ArgumentException | La unidad del ancho o la altura es !:Unit.MapUnits. |
| ArgumentOutOfRangeException | El ancho o la altura es negativo o cero. |

### Ver también

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


