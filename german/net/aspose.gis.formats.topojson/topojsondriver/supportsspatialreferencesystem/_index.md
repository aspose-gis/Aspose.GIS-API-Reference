---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "TopoJsonDriver-Methode. Bestimmt, ob das angegebene räumliche Referenzsystem vom Treiber unterstützt wird"
type: docs
weight: 60
url: /de/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Bestimmt, ob das angegebene räumliche Referenzsystem vom Treiber unterstützt wird.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Boolescher Wert, der angibt, ob das angegebene räumliche Referenzsystem vom Treiber unterstützt wird.

## Bemerkungen

Für TopoJSON ist das einzige unterstützte räumliche Referenzsystem 'null', da es keine Möglichkeit gibt, Informationen zum räumlichen Referenzsystem in einer TopoJSON‑Datei zu speichern, und die TopoJSON‑Spezifikation nicht angibt, welches räumliche Referenzsystem die Geometrien in einer TopoJSON‑Datei haben.

### Siehe auch

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


