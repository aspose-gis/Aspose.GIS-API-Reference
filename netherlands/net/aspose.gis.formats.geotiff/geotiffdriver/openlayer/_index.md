---
title: "GeoTiffDriver.OpenLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoTiffDriver methode. Opent de laag voor lezen"
type: docs
weight: 20
url: /nl/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Opent de laag voor lezen.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | RasterDriverOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentException | Optiesobject heeft een onjuist type voor deze driver. |
| ArgumentNullException | Het pad is `null`. |
| IOException | Er is een I/O-fout opgetreden. |
| NotSupportedException | Driver kan rasterlagen niet openen (zie [`CanOpenLayers`](../canopenlayers/)). |

### Zie ook

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

Opent een laag voor lezen.

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | String | Pad naar het bestand. |
| opties | GeoTiffOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Zie ook

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

Opent een laag voor lezen.

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| pad | AbstractPath | Pad naar het bestand. |
| opties | GeoTiffOptions | Driver-specifieke opties. |

### Retourwaarde

Een instantie van [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Zie ook

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


