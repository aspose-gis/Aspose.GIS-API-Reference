---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método EsriAsciiDriver. Abre la capa para lectura"
type: docs
weight: 20
url: /es/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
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
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Abre una capa para lectura.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | EsriAsciiOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Abre una capa para lectura.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | EsriAsciiOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


