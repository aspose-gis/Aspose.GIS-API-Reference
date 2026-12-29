---
title: "Map.Extent"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Map-Eigenschaft. Gibt die Grenzen der zu rendernden Karte an. Wenn null, wird der Umfang während des Renderns berechnet, um alle Geometrien in allen Ebenen einzuschließen"
type: docs
weight: 40
url: /de/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Gibt die Grenzen der zu rendernden Karte an. Wenn auf `null` gesetzt, wird der Umfang während des Renderns berechnet, um alle Geometrien in allen Ebenen einzuschließen.

```csharp
public Extent Extent { get; set; }
```

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) ist `false`. [`Width`](../../../aspose.gis/extent/width/) ist kleiner oder gleich null. [`Height`](../../../aspose.gis/extent/height/) ist kleiner oder gleich null. [`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) ist `null`. |

## Bemerkungen

Wenn das räumliche Referenzsystem des Umfangs nicht dem räumlichen Referenzsystem der Karte entspricht, wird der Umfang während des Renderns in das Ziel-räumliche Referenzsystem transformiert.

### Siehe auch

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


