---
title: "Map.Render"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Map. Renderiza el mapa en un archivo"
type: docs
weight: 140
url: /es/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

Renderiza el mapa en un archivo.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| outputPath | String | Ruta al archivo de salida. |
| renderer | Renderizador | Renderizador a usar. |

### Ver también

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

Renderiza el mapa en un archivo.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| outputPath | AbstractPath | Ruta al archivo de salida. |
| renderer | Renderizador | Renderizador a usar. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Cualquier argumento `null`. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../../aspose.gis/gisexception/) | Un error al procesar o leer datos GIS. |

### Ver también

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


