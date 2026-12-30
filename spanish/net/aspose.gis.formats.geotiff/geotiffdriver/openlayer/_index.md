---
title: "GeoTiffDriver.OpenLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de GeoTiffDriver. Abre la capa para lectura"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Abre la capa para lectura.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

Abre una capa para lectura.

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | GeoTiffOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

Abre una capa para lectura.

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | GeoTiffOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


