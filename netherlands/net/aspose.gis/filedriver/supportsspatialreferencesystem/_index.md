---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileDriver-methode. Bepaalt of het opgegeven ruimtelijk referentiesysteem wordt ondersteund door de driver"
type: docs
weight: 100
url: /nl/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Bepaalt of het opgegeven ruimtelijk referentiesysteem door de driver wordt ondersteund.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Ruimtelijk referentiesysteem. |

### Retourwaarde

Booleaanse waarde die aangeeft of het opgegeven ruimtelijk referentiesysteem wordt ondersteund door de driver. `null` wordt beschouwd als ondersteund door elke driver.

## Opmerkingen

Als het ruimtelijk referentiesysteem niet wordt ondersteund en je het doorgeeft aan de [`CreateLayer`](../createlayer/) methode, wordt een NotSupportedException gegooid.

### Zie ook

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


