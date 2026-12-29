---
title: "TopoJsonDriver.CreateLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "TopoJsonDriver-Methode. Erstellt einen Layer und öffnet ihn zum Hinzufügen neuer Features"
type: docs
weight: 40
url: /de/net/aspose.gis.formats.topojson/topojsondriver/createlayer/
---
## CreateLayer(string, TopoJsonOptions) {#createlayer_9}

Erstellt eine Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public VectorLayer CreateLayer(string path, TopoJsonOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | TopoJsonOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Die Ebene existiert bereits. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [TopoJsonOptions](../../topojsonoptions/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, TopoJsonOptions) {#createlayer_3}

Erstellt eine Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public VectorLayer CreateLayer(AbstractPath path, TopoJsonOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | TopoJsonOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Die Ebene existiert bereits. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [TopoJsonOptions](../../topojsonoptions/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Erstellt eine Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Die Ebene existiert bereits. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, TopoJsonOptions, SpatialReferenceSystem) {#createlayer_4}

Erstellt eine Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public VectorLayer CreateLayer(AbstractPath path, TopoJsonOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | TopoJsonOptions | Treiber-spezifische Optionen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Die Ebene existiert bereits. |
| NotSupportedException | Räumliches Referenzsystem wird vom Treiber nicht unterstützt. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [TopoJsonOptions](../../topojsonoptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


