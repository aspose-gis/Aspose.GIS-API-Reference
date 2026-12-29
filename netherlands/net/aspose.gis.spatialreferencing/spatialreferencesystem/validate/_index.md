---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem‑methode. Bepaal of deze SRS geldig is"
type: docs
weight: 240
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

Bepaal of dit SRS geldig is.

```csharp
public abstract bool Validate(out string errorMessage)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| errorMessage | String& | Als de methode `false` retourneert, is dit de beschrijving van de ongeldig‑status. |

### Retourwaarde

`true` als SRS geldig is, `false` anders.

## Opmerkingen

Een geldige SRS moet een geldig ellipsoïde hebben. - Geographic SRS moet precies één East/West-as, precies één North/South-as en een optionele Up/Down-as hebben (de optionele as is aanwezig wanneer de geographic SRS een samengestelde van een 2D geographic SRS en een vertical SRS is). - Projected SRS moet precies één East/West-as, precies één North/South-as en een optionele Up/Down-as hebben (de optionele as is aanwezig wanneer de projected SRS een samengestelde van een 2D geographic SRS en een vertical SRS is). - Geocentric SRS moet precies één East/West-as, precies één North/South-as en precies één Other-as hebben. - Vertical SRS moet precies één Up/Down-as hebben. - Local SRS moet minstens één as hebben. Asrichtingen meten niet. - Compound SRS moet een combinatie zijn van een geldige Geographic/Projected en een geldige Vertical SRS.

### Zie ook

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


