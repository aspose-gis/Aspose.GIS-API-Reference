---
title: "RasterLayer.Crop"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método RasterLayer. Recorta la capa ráster usando una forma geométrica y una máscara de banda"
type: docs
weight: 110
url: /es/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Recorta la capa raster usando una forma geométrica (y máscara de banda).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| geometría | IGeometry | Geometría que representa la forma. |
| máscaras | Double[] | Máscara para la capa recortada |

### Valor devuelto

La capa raster recortada. Si no se encuentran intersecciones devuelve `null`.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento no puede ser nulo. Nombre del parámetro: geometry. |
| NotSupportedException | El argumento no puede ser diferente de un polígono o superficie. Nombre del parámetro: geometry. |
| InvalidOperationException | La capa original no puede ser otro CropRasterLayer. |
| [GisException](../../../aspose.gis/gisexception/) | Error al recortar la capa. |

### Ver también

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Recorta la capa raster usando una máscara de banda).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| máscaras | Double[] | Máscara para la capa recortada |

### Valor devuelto

La capa raster recortada. Si no se encuentran intersecciones devuelve `null`.

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException |  |

### Ver también

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


