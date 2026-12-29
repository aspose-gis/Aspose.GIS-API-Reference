---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem Methode. Erstellt ein vertikales SRS"
type: docs
weight: 390
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Erstellt ein vertikales SRS.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Name | String | Name des SRS. Wenn `null`. |
| verticalDatum | VerticalDatum | Datum, das im SRS verwendet wird. |
| verticalUnit | Unit | Einheit, die im SRS verwendet wird. Wenn `null`, wird [`Meter`](../../unit/meter/) verwendet. |
| verticalAxis | Achse | Achse mit "up" oder "down" Richtung, die im SRS verwendet werden soll. Wenn `null`, wird eine Achse mit up‑Richtung verwendet. |
| Bezeichner | Bezeichner | Bezeichner, der dem SRS angehängt wird. Das Anhängen eines Bezeichners ändert keine anderen SRS‑Parameter. Es liegt an Ihnen, die Konsistenz von Bezeichner und SRS‑Parametern sicherzustellen. |

### Rückgabewert

Neues vertikales SRS.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | *verticalAxis* Richtung ist nicht up oder down. |
| ArgumentNullException | Einige der erforderlichen Parameter sind null. |

### Siehe auch

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


