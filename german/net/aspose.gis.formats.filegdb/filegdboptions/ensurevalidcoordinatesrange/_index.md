---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbOptions property. Ob Koordinaten im gültigen Bereich liegen sollen."
type: docs
weight: 30
url: /de/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Ob Koordinaten im gültigen Bereich liegen sollen.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Bemerkungen

Dies ist eine Erstellungsoption und beeinflusst das Lesen und Bearbeiten nicht. Wenn sie auf `true` gesetzt ist, wird beim Versuch, eine Koordinate mit Werten außerhalb des gültigen Bereichs zu schreiben, eine Ausnahme ausgelöst. Wenn sie auf `false` gesetzt ist, wird eine solche Koordinate stillschweigend geschrieben. Der gültige Bereich wird durch [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) definiert. Siehe die Dokumentation zu [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/), um zu lesen, wie der gültige Bereich aus dem Koordinaten‑Präzisionsgitter ermittelt wird. Standard ist `false`.

### Siehe auch

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


