---
title: "FileGdbOptions.ZTolerance"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbOptions Eigenschaft. Z‑Einrasttoleranz"
type: docs
weight: 110
url: /de/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Z‑Einrast‑Toleranz.

```csharp
public double? ZTolerance { get; set; }
```

## Bemerkungen

Dies ist eine Erstellungsoption und beeinflusst das Lesen und Bearbeiten nicht. Dieser Parameter steuert eine Einrasttoleranz, die für erweiterte ArcGIS‑Funktionen verwendet wird. Er beeinflusst das Verhalten von Aspose.GIS nicht, kann aber von ArcGIS genutzt werden. Die Einheit des Parameters ist die Einheit des räumlichen Referenzsystems. Wenn er auf `null` gesetzt ist, wird der Standardwert verwendet. Wenn das räumliche Referenzsystem unbekannt ist oder weniger als drei Dimensionen hat, beträgt der Standardwert 0,001. Hat das räumliche Referenzsystem drei Dimensionen, beträgt der Standardwert 0,001 Meter, umgerechnet in die Einheit der dritten Dimension.

### Siehe auch

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


