---
title: "OsmXmlDriver.CreateLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "OsmXmlDriver-metod. Skapar ett lager och öppnar det för att lägga till nya funktioner"
type: docs
weight: 40
url: /sv/net/aspose.gis.formats.osmxml/osmxmldriver/createlayer/
---
## CreateLayer(string, OsmXmlOptions) {#createlayer_8}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(string path, OsmXmlOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | OsmXmlOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [OsmXmlOptions](../../osmxmloptions/)
* class [OsmXmlDriver](../)
* namespace [Aspose.Gis.Formats.OsmXml](../../osmxmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | DriverOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [OsmXmlDriver](../)
* namespace [Aspose.Gis.Formats.OsmXml](../../osmxmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, OsmXmlOptions, SpatialReferenceSystem) {#createlayer_9}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(string path, OsmXmlOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | OsmXmlOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |
| NotSupportedException | Spatial referenssystem stöds inte av drivrutinen. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [OsmXmlOptions](../../osmxmloptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [OsmXmlDriver](../)
* namespace [Aspose.Gis.Formats.OsmXml](../../osmxmldriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, OsmXmlOptions, SpatialReferenceSystem) {#createlayer_3}

Skapar ett lager och öppnar det för att lägga till nya funktioner.

```csharp
public VectorLayer CreateLayer(AbstractPath path, OsmXmlOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | OsmXmlOptions | Drivrutinsspecifika alternativ. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial referenssystem. |

### Returvärde

En instans av [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Lagret finns redan. |
| NotSupportedException | Spatial referenssystem stöds inte av drivrutinen. |

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [OsmXmlOptions](../../osmxmloptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [OsmXmlDriver](../)
* namespace [Aspose.Gis.Formats.OsmXml](../../osmxmldriver/)
* assembly [Aspose.GIS](../../../)


