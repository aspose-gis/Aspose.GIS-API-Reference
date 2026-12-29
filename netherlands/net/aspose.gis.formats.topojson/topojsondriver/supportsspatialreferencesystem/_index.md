---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "TopoJsonDriver method. Bepaalt of het opgegeven ruimtelijk referentiesysteem wordt ondersteund door de driver"
type: docs
weight: 60
url: /nl/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Bepaalt of het opgegeven ruimtelijk referentiesysteem door de driver wordt ondersteund.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Booleaanse waarde, die aangeeft of het opgegeven ruimtelijk referentiesysteem wordt ondersteond door de driver.

## Opmerkingen

Voor TopoJSON is het enige ondersteunde ruimtelijk referentiesysteem 'null', omdat er geen manier is om ruimtelijk referentiesysteeminformatie op te slaan in een TopoJSON‑bestand en de TopoJSON‑specificatie niet specificeert wat het ruimtelijk referentiesysteem van geometrieën in een TopoJSON‑bestand is.

### Zie ook

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


