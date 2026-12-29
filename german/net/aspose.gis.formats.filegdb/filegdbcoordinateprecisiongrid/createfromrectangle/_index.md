---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbCoordinatePrecisionGrid-Methode. Erstellt ein neues FileGdbCoordinatePrecisionGrid, sodass alle Werte innerhalb eines Rechtecks darstellbar sind."
type: docs
weight: 20
url: /de/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

Erstellt ein neues `FileGdbCoordinatePrecisionGrid`, sodass alle Werte innerhalb eines Rechtecks darstellbar sind.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| p1 | IPoint | Eine Ecke des Rechtecks. |
| p2 | IPoint | Gegenüberliegende Ecke des Rechtecks. Muss die gleichen Abmessungen wie *p1* haben. |

### Rückgabewert

Der `FileGdbCoordinatePrecisionGrid`, sodass alle Werte innerhalb eines Rechtecks darstellbar sind. Werte außerhalb des Rechtecks sind nicht darstellbar, daher müssen alle Koordinaten, die in den FileGDB‑Layer geschrieben werden, innerhalb des Rechtecks liegen.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | *p1* und *p2* bilden kein gültiges nicht leeres Rechteck: *p1* oder *p2* ist leer. Die 'HasZ'-Flags von *p1* entsprechen nicht dem 'HasZ'-Flag von *p2*. Die 'HasM'-Flags von *p1* entsprechen nicht dem 'HasM'-Flag von *p2*. Die 'X'-Koordinate von *p1* ist gleich der 'X'-Koordinate von *p2*. Die 'Y'-Koordinate von *p1* ist gleich der 'Y'-Koordinate von *p2*. Die 'Z'-Koordinate von *p1* ist gleich der 'Z'-Koordinate von *p2*. Die 'M'-Koordinate von *p1* ist gleich der 'M'-Koordinate von *p2*. Jede Koordinate ist NaN oder unendlich. |

### Siehe auch

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


