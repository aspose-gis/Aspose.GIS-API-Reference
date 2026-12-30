---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileDriver-metod. Avgör om det angivna rumsliga referenssystemet stöds av drivrutinen"
type: docs
weight: 100
url: /sv/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Bestämmer om det angivna rumsliga referenssystemet stöds av drivrutinen.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

Booleskt värde som indikerar om det angivna rumsliga referenssystemet stöds av drivrutinen. `null` anses stödjas av alla drivrutiner.

## Anmärkningar

Om det rumsliga referenssystemet inte stöds och du skickar det till [`CreateLayer`](../createlayer/) metoden, kommer ett NotSupportedException att kastas.

### Se även

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


