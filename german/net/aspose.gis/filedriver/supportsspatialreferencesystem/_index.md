---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileDriver-Methode. Bestimmt, ob das angegebene räumliche Referenzsystem vom Treiber unterstützt wird"
type: docs
weight: 100
url: /de/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Bestimmt, ob das angegebene räumliche Referenzsystem vom Treiber unterstützt wird.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Boolescher Wert, der angibt, ob das angegebene räumliche Referenzsystem vom Treiber unterstützt wird. `null` wird von jedem Treiber als unterstützt angesehen.

## Bemerkungen

Wenn das räumliche Referenzsystem nicht unterstützt wird und Sie es an die [`CreateLayer`](../createlayer/)-Methode übergeben, wird eine NotSupportedException ausgelöst.

### Siehe auch

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


