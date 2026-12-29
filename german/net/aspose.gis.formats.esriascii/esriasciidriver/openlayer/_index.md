---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "EsriAsciiDriver Methode. Öffnet das Layer zum Lesen"
type: docs
weight: 20
url: /de/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Öffnet die Ebene zum Lesen.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Öffnet eine Ebene zum Lesen.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | String | Pfad zur Datei. |
| Optionen | EsriAsciiOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Öffnet eine Ebene zum Lesen.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Pfad | AbstractPath | Pfad zur Datei. |
| Optionen | EsriAsciiOptions | Treiber-spezifische Optionen. |

### Rückgabewert

Eine Instanz von [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


