---
title: "FileGdbDriver.CreateLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileGdbDriver Methode. Erstellt einen Layer und öffnet ihn zum Hinzufügen neuer Features"
type: docs
weight: 60
url: /de/net/aspose.gis.formats.filegdb/filegdbdriver/createlayer/
---
## CreateLayer(string, FileGdbOptions) {#createlayer_8}

Erstellt eine Ebene und öffnet sie zum Hinzufügen neuer Features.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | FileGdbOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException | Die Ebene existiert bereits. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, FileGdbOptions, SpatialReferenceSystem) {#createlayer_9}

Erstellt einen Layer und öffnet ihn zum Anhängen.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | FileGdbOptions | Treiber-spezifische Optionen. |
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
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Erstellt einen Layer und öffnet ihn zum Anhängen.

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
| NotSupportedException | Räumliches Referenzsystem wird vom Treiber nicht unterstützt. |

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, FileGdbOptions, SpatialReferenceSystem) {#createlayer_3}

Erstellt einen Layer und öffnet ihn zum Anhängen.

```csharp
public VectorLayer CreateLayer(AbstractPath path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | FileGdbOptions | Treiber-spezifische Optionen. |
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
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


