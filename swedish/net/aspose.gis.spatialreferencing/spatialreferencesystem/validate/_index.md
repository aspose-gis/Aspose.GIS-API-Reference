---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Bestäm om detta SRS är giltigt"
type: docs
weight: 240
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Bestäm om detta SRS är giltigt.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| errorMessage | String& | Om metoden returnerar `false`, är detta beskrivning av ogiltigheten. |

### Returvärde

`true` om SRS är giltig, `false` annars.

## Anmärkningar

En giltig SRS måste ha en giltig ellipsoid. - Geographic SRS måste ha exakt en öst/väst-axel, exakt en nord/syd-axel och en valfri upp/ned-axel (den valfria axeln finns när Geographic SRS är en sammansatt av 2D Geographic SRS och vertikal SRS). - Projected SRS måste ha exakt en öst/väst-axel, exakt en nord/syd-axel och en valfri upp/ned-axel (den valfria axeln finns när Projected SRS är en sammansatt av 2D Geographic SRS och vertikal SRS). - Geocentric SRS måste ha exakt en öst/väst-axel, exakt en nord/syd-axel och exakt en annan axel. - Vertical SRS måste ha exakt en upp/ned-axel. - Local SRS måste ha minst en axel. Axlarnas riktningar räknas inte. - Compound SRS måste vara en kombination av en giltig Geographic/Projected och en giltig Vertical SRS.

### Se även

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


