---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbOptions Eigenschaft. X‑ und Y‑Einrasttoleranz"
type: docs
weight: 100
url: /de/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

X‑ und Y‑Einrast‑Toleranz.

```csharp
public double? XYTolerance { get; set; }
```

## Bemerkungen

Dies ist eine Erstellungsoption und beeinflusst das Lesen und Bearbeiten nicht. Dieser Parameter steuert eine Einrasttoleranz, die für erweiterte ArcGIS‑Funktionen verwendet wird. Er beeinflusst das Verhalten von Aspose.GIS nicht, kann aber von ArcGIS genutzt werden. Die Einheit des Parameters ist die Einheit des räumlichen Referenzsystems. Wenn er auf `null` gesetzt ist, wird der Standardwert verwendet. Der Standardwert hängt vom räumlichen Referenzsystem ab und beträgt 0,000000008983153 Grad für geografische Systeme oder 0,001 Meter für projizierte Systeme (Werte werden in die Einheiten des räumlichen Referenzsystems umgerechnet). Ist das räumliche Referenzsystem unbekannt, beträgt der Standardwert 0,001.

### Siehe auch

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


