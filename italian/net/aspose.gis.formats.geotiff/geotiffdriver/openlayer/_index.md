---
title: "GeoTiffDriver.OpenLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "GeoTiffDriver metodo. Apre il layer per la lettura"
type: docs
weight: 20
url: /it/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Apre il livello per la lettura.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | RasterDriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer raster (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

Apre un layer per la lettura.

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | GeoTiffOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

Apre un layer per la lettura.

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | GeoTiffOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


