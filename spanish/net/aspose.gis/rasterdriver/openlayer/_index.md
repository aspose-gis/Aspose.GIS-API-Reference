---
title: "RasterDriver.OpenLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RasterDriver. Abre la capa para lectura"
type: docs
weight: 20
url: /es/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Abre la capa para lectura.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | RasterDriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas raster (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Abre la capa para lectura.

```csharp
public RasterLayer OpenLayer(string path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas raster (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Abre la capa para lectura.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas raster (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Abre la capa para lectura.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | RasterDriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas raster (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


