---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "TopoJsonOptions-Eigenschaft. Gibt das Transformationsobjekt an, das verwendet wird, um Koordinaten zu quantisieren und Bögen im ausgegebenen TopoJSON delta‑kodieren."
type: docs
weight: 60
url: /de/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Gibt das Transformationsobjekt an, das verwendet wird, um Koordinaten zu quantisieren und Bögen im Ausgabe‑TopoJSON delta‑zu codieren.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Bemerkungen

Dies ist eine Schreiboption – sie beeinflusst das Lesen nicht. Diese Option ist wechselseitig exklusiv zu [`QuantizationNumber`](../quantizationnumber/) – nur eine der beiden Optionen kann nicht `null` sein. Wenn sie nicht `null` ist – werden die ausgegebenen TopoJSON‑Koordinaten quantisiert und die Bögen mit dem angegebenen Transformationsobjekt delta‑kodiert. Weitere Details zum Transformationsobjekt finden Sie in der TopoJSON‑Spezifikation. Standardwert ist `null`.

### Siehe auch

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


