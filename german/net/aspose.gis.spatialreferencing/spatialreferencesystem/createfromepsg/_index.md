---
title: "SpatialReferenceSystem.CreateFromEpsg"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem‑Methode. Erstellt ein räumliches Referenzsystem basierend auf dem angegebenen EPSG‑Code."
type: docs
weight: 10
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/
---
## SpatialReferenceSystem.CreateFromEpsg method

Erstellt ein räumliches Referenzsystem basierend auf dem angegebenen EPSG-Code.

```csharp
public static SpatialReferenceSystem CreateFromEpsg(int epsg)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| epsg | Int32 | EPSG‑Code des räumlichen Referenzsystems. |

### Rückgabewert

Ein neues räumliches Referenzsystem mit dem angegebenen EPSG‑Code.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Argument ist nicht positiv. |
| NotSupportedException | Der angegebene EPSG‑Code ist unbekannt. |

### Siehe auch

* method [TryCreateFromEpsg](../trycreatefromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


