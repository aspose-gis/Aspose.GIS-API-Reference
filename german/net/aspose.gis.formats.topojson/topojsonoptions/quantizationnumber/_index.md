---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "TopoJsonOptions-Eigenschaft. Gibt die zu verwendende Quantisierungszahl an, um Koordinaten zu quantisieren und Bögen im ausgegebenen TopoJSON delta‑kodiert zu speichern"
type: docs
weight: 50
url: /de/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Gibt die zu verwendende Quantisierungszahl an, um Koordinaten zu quantisieren und Bögen im Ausgabe‑TopoJSON delta‑zu codieren.

```csharp
public int? QuantizationNumber { get; set; }
```

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Argument ist kleiner als zwei. |

## Bemerkungen

Dies ist eine Schreiboption – sie wirkt sich nicht auf das Lesen aus. Diese Option ist wechselseitig ausschließend zu [`Transform`](../transform/) – nur eine der beiden Optionen kann nicht `null` sein. Wenn dies nicht `null` ist – werden die ausgegebenen TopoJSON‑Koordinaten quantisiert und die Bögen mit der angegebenen Quantisierungszahl delta‑kodiert. Die Quantisierungszahl bestimmt die maximale Anzahl darstellbarer Werte pro Dimension in den resultierenden quantisierten Koordinaten; typischerweise wird eine Zehnerpotenz gewählt. Standardwert ist `null`.

### Siehe auch

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


