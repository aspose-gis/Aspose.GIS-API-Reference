---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbCoordinatePrecisionGrid-Eigenschaft. Gibt die Skalierung der X- und Y-Koordinaten zurück oder legt sie fest. Wenn null gesetzt, wird der Standardwert verwendet."
type: docs
weight: 60
url: /de/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Liest oder setzt die Skalierung der X‑ und Y‑Koordinaten. Wenn auf `null` gesetzt, wird der Standardwert verwendet.

```csharp
public double? XYScale { get; set; }
```

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Argument ist nicht positiv. |

## Bemerkungen

Standardwert ist `1e9` für [`VectorLayer`](../../../aspose.gis/vectorlayer/) mit geografischem [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) und `XYScale = 1 / XYTolerance * 10` für [`VectorLayer`](../../../aspose.gis/vectorlayer/) mit projiziertem [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Siehe auch

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


