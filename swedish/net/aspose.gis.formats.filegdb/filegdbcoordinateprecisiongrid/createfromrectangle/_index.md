---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbCoordinatePrecisionGrid‑metod. Skapar en ny FileGdbCoordinatePrecisionGrid så att alla värden inom en rektangel kan representeras."
type: docs
weight: 20
url: /sv/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Skapar en ny `FileGdbCoordinatePrecisionGrid` så att alla värden inom en rektangel kan representeras.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| p1 | IPoint | Ett hörn av rektangeln. |
| p2 | IPoint | Motsatt hörn av rektangeln. Måste ha samma dimensioner som *p1*. |

### Returvärde

Den `FileGdbCoordinatePrecisionGrid` så att alla värden inom en rektangel kan representeras. Värden utanför rektangeln kan inte representeras, så alla koordinater som ska skrivas till ett FileGDB‑lager måste ligga inom rektangeln.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | *p1* och *p2* bildar inte en giltig icke‑tom rektangel: *p1* eller *p2* är tom. 'HasZ'-flaggan för *p1* är inte lika med 'HasZ'-flaggan för *p2* 'HasM'-flaggan för *p1* är inte lika med 'HasM'-flaggan för *p2* 'X'-koordinaten för *p1* är lika med 'X'-koordinaten för *p2* 'Y'-koordinaten för *p1* är lika med 'Y'-koordinaten för *p2* 'Z'-koordinaten för *p1* är lika med 'Z'-koordinaten för *p2* 'M'-koordinaten för *p1* är lika med 'M'-koordinaten för *p2* Någon koordinat är NaN eller oändlig. |

### Se även

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


