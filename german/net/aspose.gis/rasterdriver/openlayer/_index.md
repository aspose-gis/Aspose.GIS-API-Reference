---
title: "RasterDriver.OpenLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RasterDriver-Methode. Öffnet die Ebene zum Lesen"
type: docs
weight: 20
url: /de/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Öffnet die Ebene zum Lesen.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | RasterDriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Rasterebenen nicht öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Öffnet die Ebene zum Lesen.

```csharp
public RasterLayer OpenLayer(string path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |

### Rückgabewert

Eine Instanz von [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Rasterebenen nicht öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Öffnet die Ebene zum Lesen.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |

### Rückgabewert

Eine Instanz von [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Der Pfad ist `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Rasterebenen nicht öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Öffnet die Ebene zum Lesen.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | RasterDriverOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentException | Options-Objekt hat einen falschen Typ für diesen Treiber. |
| ArgumentNullException | Der Pfad ist `null`. |
| IOException | Ein I/O-Fehler ist aufgetreten. |
| NotSupportedException | Treiber kann Rasterebenen nicht öffnen (siehe [`CanOpenLayers`](../canopenlayers/)). |

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


