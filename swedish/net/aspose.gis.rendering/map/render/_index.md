---
title: "Map.Render"
second_title: "Aspose.GIS för .NET API-referens"
description: "Map-metod. Renderar kartan till en fil."
type: docs
weight: 140
url: /sv/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

Renderar kartan till en fil.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| outputPath | String | Sökväg till utdatafilen. |
| renderer | Renderare | Renderare att använda. |

### Se även

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

Renderar kartan till en fil.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| outputPath | AbstractPath | Sökväg till utdatafilen. |
| renderer | Renderare | Renderare att använda. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Något argument `null`. |
| IOException | Ett I/O‑fel inträffade. |
| [GisException](../../../aspose.gis/gisexception/) | Ett fel uppstod vid bearbetning eller läsning av GIS‑data. |

### Se även

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


