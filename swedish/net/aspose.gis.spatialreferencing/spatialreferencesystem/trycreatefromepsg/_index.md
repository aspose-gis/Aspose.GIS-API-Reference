---
title: "SpatialReferenceSystem.TryCreateFromEpsg"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapa ett referenssystem baserat på den angivna EPSG‑koden"
type: docs
weight: 400
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/
---
## SpatialReferenceSystem.TryCreateFromEpsg method

Skapa ett rumligt referenssystem baserat på den angivna EPSG-koden.

```csharp
public static bool TryCreateFromEpsg(int epsg, out SpatialReferenceSystem value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| epsg | Int32 | EPSG‑kod för referenssystemet. |
| värde | SpatialReferenceSystem& | När den här metoden returnerar `true` innehåller den ett SRS med den angivna EPSG-koden; annars innehåller den `null`. |

### Returvärde

`true` om den angivna EPSG-koden är känd och SRS skapades; `false` annars.

### Se även

* method [CreateFromEpsg](../createfromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


