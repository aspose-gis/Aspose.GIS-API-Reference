---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileDriver-Methode. Erstellt die Ebene und öffnet sie zum Anhängen"
type: docs
weight: 60
url: /de/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(string path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Vektorebenen nicht erstellen (siehe [`CanCreateLayers`](../cancreatelayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Vektorebenen nicht erstellen (siehe [`CanCreateLayers`](../cancreatelayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Vektorebenen nicht erstellen (siehe [`CanCreateLayers`](../cancreatelayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Vektorebenen nicht erstellen (siehe [`CanCreateLayers`](../cancreatelayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Räumliches Referenzsystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Referenzsystem unterstützt wird. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Räumliches Referenzsystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Referenzsystem unterstützt wird. |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Räumliches Referenzsystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Referenzsystem unterstützt wird. |
| NotSupportedException | Treiber kann Vektorebenen nicht erstellen (siehe [`CanCreateLayers`](../cancreatelayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Erstellt die Ebene und öffnet sie zum Anhängen.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | DriverOptions | Treiber-spezifische Optionen. |
| spatialReferenceSystem | SpatialReferenceSystem | Räumliches Referenzsystem. |

### Rückgabewert

Eine Instanz von [`VectorLayer`](../../vectorlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| [GisException](../../gisexception/) | Fehler beim Schreiben des Features in die Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Räumliches Referenzsystem wird vom Treiber nicht unterstützt. Verwenden Sie [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/), um zu prüfen, ob das räumliche Referenzsystem unterstützt wird. |
| NotSupportedException | Treiber kann Vektorebenen nicht erstellen (siehe [`CanCreateLayers`](../cancreatelayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


