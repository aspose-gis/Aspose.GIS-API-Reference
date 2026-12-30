---
title: "ShapefileDriver.EditLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "ShapefileDriver metod. Öppnar ett lager för redigering"
type: docs
weight: 50
url: /sv/net/aspose.gis.formats.shapefile/shapefiledriver/editlayer/
---
## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Öppnar ett lager för redigering.

```csharp
public override VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fel vid läsning av objektet från filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(string, ShapefileOptions) {#editlayer_3}

Öppnar ett lager för redigering.

```csharp
public VectorLayer EditLayer(string path, ShapefileOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | ShapefileOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, ShapefileOptions) {#editlayer_1}

Öppnar ett lager för redigering.

```csharp
public VectorLayer EditLayer(AbstractPath path, ShapefileOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | ShapefileOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


