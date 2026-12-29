---
title: "ShapefileDriver.EditLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "ShapefileDriver methode. Opent een laag voor bewerking"
type: docs
weight: 50
url: /nl/net/aspose.gis.formats.shapefile/shapefiledriver/editlayer/
---
## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Opent een laag voor bewerking.

```csharp
public override VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | DriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fout bij het lezen van de feature uit het bestand. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(string, ShapefileOptions) {#editlayer_3}

Opent een laag voor bewerking.

```csharp
public VectorLayer EditLayer(string path, ShapefileOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | ShapefileOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, ShapefileOptions) {#editlayer_1}

Opent een laag voor bewerking.

```csharp
public VectorLayer EditLayer(AbstractPath path, ShapefileOptions options = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | ShapefileOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


