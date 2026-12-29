---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo RasterLayer. Ritaglia il livello raster utilizzando una forma geometrica e una maschera di banda"
type: docs
weight: 110
url: /it/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Ritaglia il layer raster usando una forma geometrica (e maschera di banda).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| geometria | IGeometry | La geometria rappresenta la forma. |
| maschere | Double[] | Maschera per il livello di ritaglio |

### Valore di ritorno

Il livello raster ritagliato. Se non vengono trovate intersezioni restituisce `null`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento non può essere nullo. Nome parametro: geometry. |
| NotSupportedException | L'argomento non può essere diverso da un poligono o da una superficie. Nome parametro: geometry. |
| InvalidOperationException | Il livello originale non può essere un altro CropRasterLayer. |
| [GisException](../../../aspose.gis/gisexception/) | Errore durante il ritaglio del livello. |

### Vedi anche

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Ritaglia il layer raster usando una maschera di banda).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| maschere | Double[] | Maschera per il livello di ritaglio |

### Valore di ritorno

Il livello raster ritagliato. Se non vengono trovate intersezioni restituisce `null`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException |  |

### Vedi anche

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


