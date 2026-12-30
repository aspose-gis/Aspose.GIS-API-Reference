---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS för .NET API-referens"
description: "TopoJsonDriver metod. Avgör om angivet rumsligt referenssystem stöds av drivrutinen"
type: docs
weight: 60
url: /sv/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Bestämmer om det angivna rumsliga referenssystemet stöds av drivrutinen.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

Booleskt värde som indikerar om angivet spatial referenssystem stöds av drivrutinen.

## Anmärkningar

För TopoJSON är det enda stödda rumsliga referenssystemet 'null', eftersom det inte finns något sätt att lagra information om rumsligt referenssystem i en TopoJSON-fil och TopoJSON-specifikationen specificerar inte vilket rumsligt referenssystem geometrierna i en TopoJSON-fil har.

### Se även

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


