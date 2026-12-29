---
title: "RasterDriver.OpenLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo RasterDriver. Apre il layer per la lettura"
type: docs
weight: 20
url: /it/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Apre il livello per la lettura.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Apre il livello per la lettura.

```csharp
public RasterLayer OpenLayer(string path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |

### Valore di ritorno

Un'istanza di [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer raster (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Apre il livello per la lettura.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |

### Valore di ritorno

Un'istanza di [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer raster (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Apre il livello per la lettura.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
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
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


