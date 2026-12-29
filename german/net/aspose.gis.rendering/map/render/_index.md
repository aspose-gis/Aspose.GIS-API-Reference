---
title: "Map.Render"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Map-Methode. Rendert die Karte in eine Datei"
type: docs
weight: 140
url: /de/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

Rendert die Karte in eine Datei.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| outputPath | String | Pfad zur Ausgabedatei. |
| renderer | Renderer | Zu verwendender Renderer. |

### Siehe auch

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

Rendert die Karte in eine Datei.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| outputPath | AbstractPath | Pfad zur Ausgabedatei. |
| renderer | Renderer | Zu verwendender Renderer. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Jedes Argument `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| [GisException](../../../aspose.gis/gisexception/) | Ein Fehler beim Verarbeiten oder Lesen von GIS-Daten. |

### Siehe auch

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


