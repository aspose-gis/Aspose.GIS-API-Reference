---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem‑Methode. Bestimmt, ob dieses SRS gültig ist."
type: docs
weight: 240
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Bestimmen Sie, ob dieses SRS gültig ist.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| errorMessage | String& | Wenn die Methode `false` zurückgibt, ist dies die Beschreibung der Ungültigkeit. |

### Rückgabewert

`true`, wenn das SRS gültig ist, sonst `false`.

## Bemerkungen

Gültiges SRS muss einen gültigen Ellipsoid besitzen. - Geographic SRS muss genau eine East/West‑Achse, genau eine North/South‑Achse und optional eine Up/Down‑Achse haben (die optionale Achse ist vorhanden, wenn das Geographic SRS ein Compound aus einem 2D Geographic SRS und einem vertical SRS ist). - Projected SRS muss genau eine East/West‑Achse, genau eine North/South‑Achse und optional eine Up/Down‑Achse haben (die optionale Achse ist vorhanden, wenn das Projected SRS ein Compound aus einem 2D Geographic SRS und einem vertical SRS ist). - Geocentric SRS muss genau eine East/West‑Achse, genau eine North/South‑Achse und genau eine Other‑Achse haben. - Vertical SRS muss genau eine Up/Down‑Achse haben. - Local SRS muss mindestens eine Achse haben. Die Achsenrichtungen sind nicht maßgeblich. - Compound SRS muss eine Kombination aus einem gültigen Geographic/Projected und einem gültigen Vertical SRS sein.

### Siehe auch

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


