---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FileDriver-Methode. Öffnet die Ebene zum Lesen"
type: docs
weight: 90
url: /de/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Öffnet die Ebene zum Lesen.

```csharp
public VectorLayer OpenLayer(string path)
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
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Vektor-Ebenen öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Öffnet die Ebene zum Lesen.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Vektor-Ebenen öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Öffnet die Ebene zum Lesen.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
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
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Vektor-Ebenen öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Öffnet die Ebene zum Lesen.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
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
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| [GisException](../../gisexception/) | Fehler beim Lesen des Features aus der Datei. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann keine Vektor-Ebenen öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


